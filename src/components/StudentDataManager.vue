<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'
import Papa from 'papaparse'

type StatusFormat = 'boolean' | 'boolean-upper' | 'text'
type TabFilter = 'all' | 'verified' | 'unmatched' | 'valid' | 'invalid' | 'discrepancy'

interface ProcessedRow {
	name: string
	filtered_name: string
	master_name: string
	name_mismatch: boolean
	admission_number: string
	email: string
	in_master: boolean
	match_status: 'verified' | 'unmatched' | 'blank_email'
	is_valid: boolean
	validation_status: string
	reasons: string[]
	reason_text: string
}

type SortKey = 'name' | 'admission_number' | 'email' | 'in_master' | 'validation_status' | 'reason_text'

interface DiagnosticReport {
	masterCount: number
	masterColumns: string[]
	filteredCount: number
	filteredColumns: string[]
	matchedCount: number
	unmatchedCount: number
	emptyEmailCount: number
	validCount: number
	invalidCount: number
	discrepancyCount: number
	warnings: string[]
	errors: string[]
}

const SAMPLE_MASTER_CSV = `name,admission_number,email
Aaron Paul,SJCET2023001,aaron.paul@sjcetpalai.ac.in
Bob Mathew,SJCET2023002,bob.mathew@sjcetpalai.ac.in
Catherine Rose,SJCET2023003,catherine.rose@gmail.com
David Kurian,SJCET2023004,david.kurian@sjcetpalai.ac.in
Elena Thomas,SJCET2023005,
Farhan Ali,SJCET2023006,farhan.ali_invalid_email
Grace George,SJCET2023007,grace.george@sjcetpalai.ac.in
Helen Joseph,SJCET2023008,helen.joseph@sjcetpalai.ac.in`

const SAMPLE_FILTERED_CSV = `name,admission_number
Aaron Paul,SJCET2023001
Bob Mathew,SJCET2023002
Catherine R.,SJCET2023003
David Kurian,SJCET2023004
Elena Thomas,SJCET2023005
Farhan Ali,SJCET2023006
Grace George,SJCET2023007
Unknown Student,SJCET2023999`

const masterFile = ref<File | null>(null)
const filteredFile = ref<File | null>(null)
const processedRows = ref<ProcessedRow[]>([])
const isProcessing = ref(false)
const message = ref('')
const copyMessage = ref('')
let copyTimeout: any = null
const diagnostic = ref<DiagnosticReport | null>(null)

const statusFormat = ref<StatusFormat>('boolean')
const activeTab = ref<TabFilter>('all')
const globalSearch = ref('')

const selectedIds = ref<Set<string>>(new Set())

const validationOptions = reactive({
	requireMasterMatch: true,
	requireNonEmptyEmail: true,
	requiresAt: true,
	requiresDomain: false,
	domainString: 'sjcetpalai.ac.in',
})

const columnSelection = reactive({
	name: true,
	admission_number: true,
	email: true,
	in_master: true,
	validation_status: true,
	is_valid: false,
	master_name: false,
	reason_text: true,
})

const filters = reactive({
	name: '',
	admission_number: '',
	email: '',
	validation_status: '',
	in_master: '',
})

const sortState = reactive({
	key: 'admission_number' as SortKey,
	direction: 'asc' as 'asc' | 'desc',
})

const totals = computed(() => {
	const total = processedRows.value.length
	const valid = processedRows.value.filter((r) => r.is_valid).length
	const invalid = total - valid
	const matched = processedRows.value.filter((r) => r.in_master).length
	const unmatched = total - matched
	const emptyEmail = processedRows.value.filter((r) => r.in_master && !r.email).length
	const discrepancies = processedRows.value.filter((r) => r.name_mismatch).length
	return { total, valid, invalid, matched, unmatched, emptyEmail, discrepancies }
})

const summaryText = computed(() => {
	if (!totals.value.total) return ''
	const statusLabelValid = statusFormat.value === 'boolean' ? 'true (valid)' : statusFormat.value === 'boolean-upper' ? 'TRUE (valid)' : 'valid'
	const statusLabelInvalid = statusFormat.value === 'boolean' ? 'false (invalid)' : statusFormat.value === 'boolean-upper' ? 'FALSE (invalid)' : 'invalid'
	return `Out of ${totals.value.total} student records: ${totals.value.matched} identified in Master Data (${totals.value.unmatched} unmatched), ${totals.value.valid} flagged as ${statusLabelValid}, and ${totals.value.invalid} flagged as ${statusLabelInvalid}.`
})

const hasData = computed(() => processedRows.value.length > 0)

const filteredRows = computed(() => {
	const q = globalSearch.value.trim().toLowerCase()
	const nameFilter = filters.name.trim().toLowerCase()
	const admissionFilter = filters.admission_number.trim().toLowerCase()
	const emailFilter = filters.email.trim().toLowerCase()
	const statusFilter = filters.validation_status.trim().toLowerCase()
	const masterFilter = filters.in_master

	return processedRows.value.filter((row) => {
		if (activeTab.value === 'verified' && !row.in_master) return false
		if (activeTab.value === 'unmatched' && row.in_master) return false
		if (activeTab.value === 'valid' && !row.is_valid) return false
		if (activeTab.value === 'invalid' && row.is_valid) return false
		if (activeTab.value === 'discrepancy' && !row.name_mismatch) return false

		if (q) {
			const matchesGlobal =
				row.name.toLowerCase().includes(q) ||
				row.admission_number.toLowerCase().includes(q) ||
				(row.email || '').toLowerCase().includes(q) ||
				(row.master_name || '').toLowerCase().includes(q) ||
				row.validation_status.toLowerCase().includes(q) ||
				row.reason_text.toLowerCase().includes(q)
			if (!matchesGlobal) return false
		}

		const matchesName = !nameFilter || row.name.toLowerCase().includes(nameFilter)
		const matchesAdmission =
			!admissionFilter || row.admission_number.toLowerCase().includes(admissionFilter)
		const matchesEmail = !emailFilter || (row.email || '').toLowerCase().includes(emailFilter)

		let matchesStatus = true
		if (statusFilter) {
			if (statusFilter === 'true' || statusFilter === 'valid') {
				matchesStatus = row.is_valid === true
			} else if (statusFilter === 'false' || statusFilter === 'invalid') {
				matchesStatus = row.is_valid === false
			}
		}

		let matchesMaster = true
		if (masterFilter === 'yes' || masterFilter === 'true') {
			matchesMaster = row.in_master === true
		} else if (masterFilter === 'no' || masterFilter === 'false') {
			matchesMaster = row.in_master === false
		}

		return matchesName && matchesAdmission && matchesEmail && matchesStatus && matchesMaster
	})
})

const displayRows = computed(() => {
	const rows = [...filteredRows.value]
	rows.sort((a, b) => {
		const aVal = String((a as any)[sortState.key] ?? '').toLowerCase()
		const bVal = String((b as any)[sortState.key] ?? '').toLowerCase()
		const comparison = aVal.localeCompare(bVal, undefined, { sensitivity: 'base', numeric: true })
		return sortState.direction === 'asc' ? comparison : -comparison
	})
	return rows
})

const selectedRows = computed(() => {
	return processedRows.value.filter((r) => selectedIds.value.has(normalizeId(r.admission_number)))
})

const isAllFilteredSelected = computed(() => {
	if (filteredRows.value.length === 0) return false
	return filteredRows.value.every((r) => selectedIds.value.has(normalizeId(r.admission_number)))
})

const isSomeFilteredSelected = computed(() => {
	if (filteredRows.value.length === 0) return false
	const some = filteredRows.value.some((r) => selectedIds.value.has(normalizeId(r.admission_number)))
	return some && !isAllFilteredSelected.value
})

function normalizeId(id: any): string {
	if (id === null || id === undefined) return ''
	return String(id).trim().toLowerCase()
}

function checkNameMismatch(masterName: string, filteredName: string): boolean {
	if (!masterName || !filteredName) return false
	const n1 = masterName.trim().toLowerCase().replace(/[\s._-]+/g, '')
	const n2 = filteredName.trim().toLowerCase().replace(/[\s._-]+/g, '')
	return n1 !== n2
}

function findHeaderKey(headers: string[], aliases: string[]): string | null {
	for (const alias of aliases) {
		const target = alias.toLowerCase().replace(/[\s_-]+/g, '')
		for (const h of headers) {
			const cleaned = h.toLowerCase().replace(/[\s_-]+/g, '')
			if (cleaned === target) return h
		}
	}
	for (const alias of aliases) {
		const target = alias.toLowerCase().replace(/[\s_-]+/g, '')
		for (const h of headers) {
			const cleaned = h.toLowerCase().replace(/[\s_-]+/g, '')
			if (cleaned.includes(target) || target.includes(cleaned)) return h
		}
	}
	return null
}

interface ParseCsvOutput {
	rows: Record<string, string>[]
	headers: string[]
	rawCount: number
}

async function parseCsvDetailed(file: File): Promise<ParseCsvOutput> {
	return new Promise((resolve, reject) => {
		Papa.parse<Record<string, string>>(file, {
			header: true,
			skipEmptyLines: 'greedy',
			dynamicTyping: false,
			complete: (results) => {
				const headers = results.meta.fields ? results.meta.fields.map((f) => f.trim()) : []
				const rows = (results.data as Record<string, string>[]).filter((r) => {
					if (!r) return false
					return Object.values(r).some((v) => v !== null && v !== undefined && String(v).trim() !== '')
				})
				resolve({ rows, headers, rawCount: rows.length })
			},
			error: (err) => reject(err),
		})
	})
}

function formatStatus(isValid: boolean): string {
	if (statusFormat.value === 'boolean') return isValid ? 'true' : 'false'
	if (statusFormat.value === 'boolean-upper') return isValid ? 'TRUE' : 'FALSE'
	return isValid ? 'valid' : 'invalid'
}

function evaluateRowValidation(
	email: string,
	inMaster: boolean
): { isValid: boolean; reasons: string[]; reasonText: string } {
	const trimmed = email?.trim() || ''
	const reasons: string[] = []

	if (validationOptions.requireMasterMatch && !inMaster) {
		reasons.push('Not found in Master Data (No email match)')
	}

	if (validationOptions.requireNonEmptyEmail && !trimmed) {
		if (inMaster) {
			reasons.push('Email is blank in Master Data')
		} else if (!reasons.includes('Not found in Master Data (No email match)')) {
			reasons.push('Email is missing')
		}
	}

	if (trimmed) {
		if (validationOptions.requiresAt && !trimmed.includes('@')) {
			reasons.push('Email is missing "@" symbol')
		}
		if (validationOptions.requiresDomain) {
			const expectedDomain = validationOptions.domainString.trim().toLowerCase()
			if (expectedDomain && !trimmed.toLowerCase().includes(expectedDomain)) {
				reasons.push(`Email missing domain "${validationOptions.domainString}"`)
			}
		}
	}

	const isValid = reasons.length === 0
	const reasonText = isValid ? 'All active conditions passed' : reasons.join('; ')

	return { isValid, reasons, reasonText }
}

function revalidateExisting(): void {
	processedRows.value = processedRows.value.map((row) => {
		const evaluated = evaluateRowValidation(row.email, row.in_master)
		return {
			...row,
			is_valid: evaluated.isValid,
			validation_status: formatStatus(evaluated.isValid),
			reasons: evaluated.reasons,
			reason_text: evaluated.reasonText,
		}
	})
}

watch(statusFormat, () => {
	if (hasData.value) {
		revalidateExisting()
	}
})

function setAllConditions(val: boolean) {
	validationOptions.requireMasterMatch = val
	validationOptions.requireNonEmptyEmail = val
	validationOptions.requiresAt = val
	validationOptions.requiresDomain = val
	if (hasData.value) revalidateExisting()
}

// Selection Management
function isRowSelected(adm: string): boolean {
	return selectedIds.value.has(normalizeId(adm))
}

function toggleRowSelection(adm: string) {
	const key = normalizeId(adm)
	const newSet = new Set(selectedIds.value)
	if (newSet.has(key)) {
		newSet.delete(key)
	} else {
		newSet.add(key)
	}
	selectedIds.value = newSet
}

function toggleAllFilteredSelection() {
	const newSet = new Set(selectedIds.value)
	if (isAllFilteredSelected.value) {
		for (const r of filteredRows.value) {
			newSet.delete(normalizeId(r.admission_number))
		}
	} else {
		for (const r of filteredRows.value) {
			newSet.add(normalizeId(r.admission_number))
		}
	}
	selectedIds.value = newSet
}

function selectAllTotal() {
	selectedIds.value = new Set(processedRows.value.map((r) => normalizeId(r.admission_number)))
}

function selectAllFiltered() {
	const newSet = new Set(selectedIds.value)
	for (const r of filteredRows.value) {
		newSet.add(normalizeId(r.admission_number))
	}
	selectedIds.value = newSet
}

function selectVerifiedMaster() {
	selectedIds.value = new Set(
		processedRows.value.filter((r) => r.in_master).map((r) => normalizeId(r.admission_number))
	)
}

function selectUnmatched() {
	selectedIds.value = new Set(
		processedRows.value.filter((r) => !r.in_master).map((r) => normalizeId(r.admission_number))
	)
}

function selectValid() {
	selectedIds.value = new Set(
		processedRows.value.filter((r) => r.is_valid).map((r) => normalizeId(r.admission_number))
	)
}

function selectInvalid() {
	selectedIds.value = new Set(
		processedRows.value.filter((r) => !r.is_valid).map((r) => normalizeId(r.admission_number))
	)
}

function invertSelection() {
	const newSet = new Set<string>()
	for (const r of processedRows.value) {
		const key = normalizeId(r.admission_number)
		if (!selectedIds.value.has(key)) {
			newSet.add(key)
		}
	}
	selectedIds.value = newSet
}

function clearSelection() {
	selectedIds.value = new Set()
}

async function processData() {
	if (!masterFile.value || !filteredFile.value) {
		message.value = 'Please select both Master Data and Filtered Students CSV files.'
		return
	}
	isProcessing.value = true
	message.value = ''
	diagnostic.value = null
	clearSelection()

	try {
		const [masterResult, filteredResult] = await Promise.all([
			parseCsvDetailed(masterFile.value),
			parseCsvDetailed(filteredFile.value),
		])

		const warnings: string[] = []
		const errors: string[] = []

		if (masterResult.rawCount === 0) {
			errors.push(`Master file "${masterFile.value.name}" contains 0 rows of data.`)
		}
		if (filteredResult.rawCount === 0) {
			errors.push(`Filtered file "${filteredFile.value.name}" contains 0 rows of data.`)
		}

		const admissionAliases = [
			'admission_number',
			'admission_no',
			'admissionno',
			'adm_no',
			'admno',
			'admission number',
			'adm no',
			'roll_no',
			'rollno',
			'roll number',
			'student_id',
			'reg_no',
			'regno',
			'id',
		]
		const nameAliases = ['name', 'student_name', 'studentname', 'full_name', 'fullname', 'candidate_name']
		const emailAliases = ['email', 'email_id', 'emailid', 'mail', 'mail_id', 'email_address', 'emailaddress']

		const masterAdmKey = findHeaderKey(masterResult.headers, admissionAliases)
		const masterNameKey = findHeaderKey(masterResult.headers, nameAliases)
		const masterEmailKey = findHeaderKey(masterResult.headers, emailAliases)

		const filteredAdmKey = findHeaderKey(filteredResult.headers, admissionAliases)
		const filteredNameKey = findHeaderKey(filteredResult.headers, nameAliases)

		if (!masterAdmKey) {
			errors.push(
				`Master file is missing an Admission Number column. Detected headers: [${masterResult.headers.join(', ')}]. Expected one of: admission_number, adm_no, roll_no, id.`
			)
		}
		if (!masterEmailKey) {
			warnings.push(
				`Master file does not have a recognizable Email column. Detected headers: [${masterResult.headers.join(', ')}]. Expected: email, email_id, mail.`
			)
		}
		if (!filteredAdmKey) {
			errors.push(
				`Filtered file is missing an Admission Number column. Detected headers: [${filteredResult.headers.join(', ')}]. Expected one of: admission_number, adm_no, roll_no, id.`
			)
		}

		if (errors.length > 0) {
			diagnostic.value = {
				masterCount: masterResult.rawCount,
				masterColumns: masterResult.headers,
				filteredCount: filteredResult.rawCount,
				filteredColumns: filteredResult.headers,
				matchedCount: 0,
				unmatchedCount: 0,
				emptyEmailCount: 0,
				validCount: 0,
				invalidCount: 0,
				discrepancyCount: 0,
				warnings,
				errors,
			}
			message.value = 'Failed to process data due to missing columns or empty files. See details below.'
			processedRows.value = []
			return
		}

		interface MasterEntry {
			name: string
			admission_number: string
			email: string
		}
		const masterMap = new Map<string, MasterEntry>()
		for (const row of masterResult.rows) {
			const rawAdm = masterAdmKey ? row[masterAdmKey] : ''
			const id = normalizeId(rawAdm)
			if (!id || masterMap.has(id)) continue
			masterMap.set(id, {
				name: masterNameKey && row[masterNameKey] ? String(row[masterNameKey]).trim() : '',
				admission_number: rawAdm ? String(rawAdm).trim() : '',
				email: masterEmailKey && row[masterEmailKey] ? String(row[masterEmailKey]).trim() : '',
			})
		}

		const merged: ProcessedRow[] = []
		const seen = new Set<string>()
		let matchedCount = 0
		let unmatchedCount = 0
		let emptyEmailCount = 0
		let discrepancyCount = 0

		for (const row of filteredResult.rows) {
			const rawAdm = filteredAdmKey ? row[filteredAdmKey] : ''
			const id = normalizeId(rawAdm)
			if (!id) {
				warnings.push('Encountered a row in Filtered file with an empty admission number (skipped).')
				continue
			}
			if (seen.has(id)) continue
			seen.add(id)

			const masterMatch = masterMap.get(id)
			const inMaster = Boolean(masterMatch)
			const filteredName = filteredNameKey && row[filteredNameKey] ? String(row[filteredNameKey]).trim() : ''
			const masterName = masterMatch?.name || ''
			const displayName = masterName || filteredName || ''
			const admission_number = masterMatch?.admission_number || String(rawAdm).trim()
			const email = masterMatch?.email || ''
			const isMismatch = inMaster && Boolean(filteredName) && Boolean(masterName) && checkNameMismatch(masterName, filteredName)

			if (isMismatch) discrepancyCount++

			let matchStatus: 'verified' | 'unmatched' | 'blank_email' = 'unmatched'
			if (inMaster) {
				matchedCount++
				if (!email) {
					emptyEmailCount++
					matchStatus = 'blank_email'
				} else {
					matchStatus = 'verified'
				}
			} else {
				unmatchedCount++
			}

			const evaluated = evaluateRowValidation(email, inMaster)

			merged.push({
				name: displayName,
				filtered_name: filteredName,
				master_name: masterName,
				name_mismatch: isMismatch,
				admission_number,
				email,
				in_master: inMaster,
				match_status: matchStatus,
				is_valid: evaluated.isValid,
				validation_status: formatStatus(evaluated.isValid),
				reasons: evaluated.reasons,
				reason_text: evaluated.reasonText,
			})
		}

		if (merged.length === 0) {
			warnings.push(
				`Processed 0 rows. Filtered file had ${filteredResult.rawCount} rows, but no valid admission numbers were extracted.`
			)
		} else if (matchedCount === 0 && masterResult.rawCount > 0) {
			warnings.push(
				`0 of ${merged.length} filtered students matched the Master file. Please check if admission numbers match between both CSV files (e.g. Master ID format vs Filtered ID format).`
			)
		}

		if (unmatchedCount > 0) {
			warnings.push(
				`${unmatchedCount} student(s) in the filtered list were NOT found in the Master file, causing their email to be null/missing.`
			)
		}

		if (emptyEmailCount > 0) {
			warnings.push(
				`${emptyEmailCount} student(s) were found in Master Data, but had an empty email address in the Master CSV.`
			)
		}

		if (discrepancyCount > 0) {
			warnings.push(
				`${discrepancyCount} student(s) have a slight name difference between Master and Filtered lists.`
			)
		}

		const validCount = merged.filter((r) => r.is_valid).length
		const invalidCount = merged.length - validCount

		diagnostic.value = {
			masterCount: masterResult.rawCount,
			masterColumns: masterResult.headers,
			filteredCount: filteredResult.rawCount,
			filteredColumns: filteredResult.headers,
			matchedCount,
			unmatchedCount,
			emptyEmailCount,
			validCount,
			invalidCount,
			discrepancyCount,
			warnings,
			errors,
		}

		processedRows.value = merged
		message.value = merged.length
			? `Successfully processed ${merged.length} records (${matchedCount} master matches, ${validCount} ${formatStatus(true)}, ${invalidCount} ${formatStatus(false)}).`
			: 'No valid records were generated from the uploaded files.'
	} catch (err: any) {
		message.value = `Error processing CSV files: ${err?.message || err}`
	} finally {
		isProcessing.value = false
	}
}

function onFilesSelected(files: FileList | null, target: 'master' | 'filtered') {
	if (!files?.length) return
	const file = files[0]
	if (target === 'master') masterFile.value = file
	if (target === 'filtered') filteredFile.value = file
}

function onDrop(event: DragEvent, target: 'master' | 'filtered') {
	event.preventDefault()
	onFilesSelected(event.dataTransfer?.files || null, target)
}

function onDragOver(event: DragEvent) {
	event.preventDefault()
}

function downloadCsvString(content: string, filename: string) {
	const blob = new Blob([content], { type: 'text/csv;charset=utf-8;' })
	const url = URL.createObjectURL(blob)
	const link = document.createElement('a')
	link.href = url
	link.download = filename
	link.click()
	URL.revokeObjectURL(url)
}

function downloadSampleMaster() {
	downloadCsvString(SAMPLE_MASTER_CSV, 'sample_master_data.csv')
}

function downloadSampleFiltered() {
	downloadCsvString(SAMPLE_FILTERED_CSV, 'sample_filtered_students.csv')
}

function loadSampleData() {
	const masterBlob = new Blob([SAMPLE_MASTER_CSV], { type: 'text/csv' })
	const master = new File([masterBlob], 'sample_master_data.csv', { type: 'text/csv' })

	const filteredBlob = new Blob([SAMPLE_FILTERED_CSV], { type: 'text/csv' })
	const filtered = new File([filteredBlob], 'sample_filtered_students.csv', { type: 'text/csv' })

	masterFile.value = master
	filteredFile.value = filtered
	processData()
}

function buildExportRows(source: ProcessedRow[]): any[] {
	const columns = Object.entries(columnSelection).filter(([, checked]) => checked)
	if (!columns.length) {
		message.value = 'Select at least one column to export.'
		return []
	}
	return source.map((row) => {
		const obj: Record<string, any> = {}
		for (const [key] of columns) {
			obj[key] = (row as any)[key]
		}
		return obj
	})
}

function exportCsv(rows: ProcessedRow[], filename: string) {
	if (!rows.length) {
		message.value = 'No data available for export.'
		return
	}
	const payload = buildExportRows(rows)
	if (!payload.length) return
	const csv = Papa.unparse(payload)
	downloadCsvString(csv, filename)
}

// Maximum Excel Export Actions
function exportSelected() {
	if (!selectedRows.value.length) {
		message.value = 'No rows are currently selected.'
		return
	}
	exportCsv(selectedRows.value, 'selected_students.csv')
}

function exportFiltered() {
	if (!filteredRows.value.length) {
		message.value = 'No matching rows in the current filter.'
		return
	}
	exportCsv(filteredRows.value, 'filtered_students.csv')
}

function exportAll() {
	exportCsv(processedRows.value, 'all_students.csv')
}

function exportVerified() {
	const rows = processedRows.value.filter((r) => r.in_master)
	exportCsv(rows, 'verified_master_students.csv')
}

function exportUnmatched() {
	const rows = processedRows.value.filter((r) => !r.in_master)
	exportCsv(rows, 'unmatched_students.csv')
}

function exportValid() {
	const rows = processedRows.value.filter((r) => r.is_valid)
	const filename = statusFormat.value === 'boolean' ? 'true_students.csv' : 'validated_students.csv'
	exportCsv(rows, filename)
}

function exportInvalid() {
	const rows = processedRows.value.filter((r) => !r.is_valid)
	const filename = statusFormat.value === 'boolean' ? 'false_students.csv' : 'invalid_students.csv'
	exportCsv(rows, filename)
}

function copyToExcel(rows: ProcessedRow[], label: string) {
	if (!rows.length) {
		message.value = 'No records available to copy.'
		return
	}
	const payload = buildExportRows(rows)
	if (!payload.length) return

	const headers = Object.keys(payload[0])
	const lines = [
		headers.join('\t'),
		...payload.map((row) =>
			headers.map((h) => String(row[h] ?? '').replace(/[\r\n\t]/g, ' ')).join('\t')
		),
	]
	const tsv = lines.join('\n')

	navigator.clipboard.writeText(tsv).then(
		() => {
			copyMessage.value = `📋 Copied ${rows.length} ${label} record(s) to clipboard! Paste directly into Excel (Ctrl+V).`
			if (copyTimeout) clearTimeout(copyTimeout)
			copyTimeout = setTimeout(() => {
				copyMessage.value = ''
			}, 5000)
		},
		() => {
			copyMessage.value = 'Failed to copy to clipboard. Please check browser permissions.'
		}
	)
}

function toggleColumn(key: keyof typeof columnSelection) {
	columnSelection[key] = !columnSelection[key]
}

function setSort(key: SortKey) {
	if (sortState.key === key) {
		sortState.direction = sortState.direction === 'asc' ? 'desc' : 'asc'
	} else {
		sortState.key = key
		sortState.direction = 'asc'
	}
}

function sortIndicator(key: SortKey): string {
	if (sortState.key !== key) return '↕'
	return sortState.direction === 'asc' ? '↑' : '↓'
}
</script>

<template>
	<div class="student-manager">
		<!-- Sample Data Section -->
		<section class="panel sample-section">
			<div class="sample-header">
				<div>
					<h2 class="sample-title">Download Samples & Quick Demo</h2>
					<p class="sample-desc">Download sample CSV templates or load test data in 1-click.</p>
				</div>
				<div class="sample-actions">
					<button type="button" class="btn-sample" @click="downloadSampleMaster">
						<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
						Download Master Sample (.csv)
					</button>
					<button type="button" class="btn-sample" @click="downloadSampleFiltered">
						<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
						Download Filtered Sample (.csv)
					</button>
					<button type="button" class="btn-sample demo-btn" @click="loadSampleData">
						⚡ Load Sample Data (1-Click Demo)
					</button>
				</div>
			</div>
		</section>

		<!-- Upload Section -->
		<section class="panel uploads">
			<div class="panel-header">
				<h2>Upload CSV Files</h2>
				<p>Primary identification key: <strong>admission_number</strong> (e.g. adm_no, roll_no, id, student_id)</p>
			</div>
			<div class="upload-grid">
				<div
					class="dropzone"
					@drop="(e) => onDrop(e, 'master')"
					@dragover="onDragOver"
				>
					<div class="dropzone-inner">
						<div class="drop-icon">📁</div>
						<p class="label">Master Data File</p>
						<p class="hint">Contains verified records: name, admission_number, email</p>
						<input type="file" accept=".csv" @change="(e) => onFilesSelected((e.target as HTMLInputElement).files, 'master')" />
						<p class="filename">{{ masterFile?.name || 'Drag & drop or browse .csv' }}</p>
					</div>
				</div>

				<div
					class="dropzone"
					@drop="(e) => onDrop(e, 'filtered')"
					@dragover="onDragOver"
				>
					<div class="dropzone-inner">
						<div class="drop-icon">📄</div>
						<p class="label">Filtered Students File</p>
						<p class="hint">Contains students to check: name, admission_number</p>
						<input type="file" accept=".csv" @change="(e) => onFilesSelected((e.target as HTMLInputElement).files, 'filtered')" />
						<p class="filename">{{ filteredFile?.name || 'Drag & drop or browse .csv' }}</p>
					</div>
				</div>
			</div>

			<div class="actions">
				<button class="primary" :disabled="isProcessing" @click="processData">
					{{ isProcessing ? 'Processing…' : 'Process Data & Match' }}
				</button>
				<p class="message" v-if="message">{{ message }}</p>
			</div>
		</section>

		<!-- Processing & Diagnostic Report -->
		<section class="panel diagnostic-panel" v-if="diagnostic">
			<div class="panel-header">
				<h2>Master Matching & Null Diagnostics</h2>
				<p>Diagnostic analysis explaining matched records, unmatched records, and why any data field is null.</p>
			</div>

			<div class="diagnostic-errors" v-if="diagnostic.errors.length > 0">
				<div class="diagnostic-error-item" v-for="(err, idx) in diagnostic.errors" :key="'err-' + idx">
					<strong>❌ Error:</strong> {{ err }}
				</div>
			</div>

			<div class="diagnostic-warnings" v-if="diagnostic.warnings.length > 0">
				<div class="diagnostic-warning-item" v-for="(warn, idx) in diagnostic.warnings" :key="'warn-' + idx">
					<span class="warn-icon">⚠️</span>
					<span>{{ warn }}</span>
				</div>
			</div>

			<div class="diagnostic-grid">
				<div class="diag-card">
					<span class="diag-title">Master CSV Rows</span>
					<span class="diag-val">{{ diagnostic.masterCount }}</span>
					<span class="diag-sub">Headers: {{ diagnostic.masterColumns.join(', ') || 'none' }}</span>
				</div>
				<div class="diag-card">
					<span class="diag-title">Filtered CSV Rows</span>
					<span class="diag-val">{{ diagnostic.filteredCount }}</span>
					<span class="diag-sub">Headers: {{ diagnostic.filteredColumns.join(', ') || 'none' }}</span>
				</div>
				<div class="diag-card" :class="{ 'card-success': diagnostic.matchedCount > 0 }">
					<span class="diag-title">Verified in Master</span>
					<span class="diag-val">{{ diagnostic.matchedCount }}</span>
					<span class="diag-sub">Matched by admissionNumber</span>
				</div>
				<div class="diag-card" :class="{ 'card-warn': diagnostic.unmatchedCount > 0 }">
					<span class="diag-title">Unmatched (Null Email)</span>
					<span class="diag-val">{{ diagnostic.unmatchedCount }}</span>
					<span class="diag-sub">Not in master data</span>
				</div>
				<div class="diag-card" :class="{ 'card-warn': diagnostic.emptyEmailCount > 0 }">
					<span class="diag-title">Blank Master Emails</span>
					<span class="diag-val">{{ diagnostic.emptyEmailCount }}</span>
					<span class="diag-sub">Empty in master file</span>
				</div>
			</div>
		</section>

		<!-- Totals & High-Level Summary -->
		<section class="panel summary" v-if="hasData">
			<div class="summary-grid">
				<div class="stat">
					<p class="stat-label">Total Records</p>
					<p class="stat-value">{{ totals.total }}</p>
				</div>
				<div class="stat verified-stat">
					<p class="stat-label">VERIFIED IN MASTER</p>
					<p class="stat-value">{{ totals.matched }}</p>
				</div>
				<div class="stat valid">
					<p class="stat-label">{{ formatStatus(true).toUpperCase() }} RECORDS</p>
					<p class="stat-value">{{ totals.valid }}</p>
				</div>
				<div class="stat invalid">
					<p class="stat-label">{{ formatStatus(false).toUpperCase() }} RECORDS</p>
					<p class="stat-value">{{ totals.invalid }}</p>
				</div>
				<div class="stat unmatched" v-if="totals.unmatched > 0">
					<p class="stat-label">UNMATCHED / NULL</p>
					<p class="stat-value">{{ totals.unmatched }}</p>
				</div>
			</div>
			<p class="summary-text">{{ summaryText }}</p>
		</section>

		<!-- Data Management, Selection & Excel Export Panel -->
		<section class="panel options" v-if="hasData">
			<!-- Copy Feedback Notification Toast -->
			<div class="copy-toast" v-if="copyMessage">
				{{ copyMessage }}
			</div>

			<div class="options-grid">
				<!-- Validation Rules -->
				<div class="option-col">
					<div class="col-title-row">
						<h3>Validation Rules</h3>
						<div class="condition-batch-actions">
							<button type="button" class="btn-micro" @click="setAllConditions(true)">Make All TRUE</button>
							<button type="button" class="btn-micro" @click="setAllConditions(false)">Make All FALSE</button>
						</div>
					</div>

					<label class="checkbox">
						<input
							type="checkbox"
							v-model="validationOptions.requireMasterMatch"
							@change="revalidateExisting"
						/>
						<span>Must match Master Data (Flag true if present)</span>
					</label>

					<label class="checkbox">
						<input
							type="checkbox"
							v-model="validationOptions.requireNonEmptyEmail"
							@change="revalidateExisting"
						/>
						<span>Email must not be empty / null</span>
					</label>

					<label class="checkbox">
						<input
							type="checkbox"
							v-model="validationOptions.requiresAt"
							@change="revalidateExisting"
						/>
						<span>Email must contain "@" symbol</span>
					</label>

					<label class="checkbox">
						<input
							type="checkbox"
							v-model="validationOptions.requiresDomain"
							@change="revalidateExisting"
						/>
						<span>Email domain check:</span>
					</label>
					<div class="domain-input-wrap" v-if="validationOptions.requiresDomain">
						<input
							type="text"
							class="domain-input"
							v-model="validationOptions.domainString"
							@input="revalidateExisting"
							placeholder="e.g. sjcetpalai.ac.in"
						/>
					</div>

					<div class="format-select-wrap">
						<span class="format-label">Status Flag Output:</span>
						<select v-model="statusFormat" class="format-select">
							<option value="boolean">Boolean: true / false</option>
							<option value="boolean-upper">Boolean: TRUE / FALSE</option>
							<option value="text">Text: valid / invalid</option>
						</select>
					</div>
				</div>

				<!-- Columns to Export -->
				<div class="option-col">
					<div class="col-title-row">
						<h3>Columns to Export</h3>
					</div>
					<div class="columns">
						<label class="checkbox" v-for="(checked, key) in columnSelection" :key="key">
							<input type="checkbox" :checked="checked" @change="() => toggleColumn(key as any)" />
							<span>{{ key }}</span>
						</label>
					</div>
				</div>

				<!-- Excel-Level Export Hub -->
				<div class="option-col export-hub">
					<div class="col-title-row">
						<h3>Excel & Data Export</h3>
					</div>
					
					<!-- Primary Selected Export -->
					<div class="export-group primary-export-group">
						<button
							class="btn-excel-primary"
							:disabled="selectedRows.length === 0"
							@click="exportSelected"
						>
							📥 Export Selected Rows ({{ selectedRows.length }})
						</button>
						<button
							class="btn-excel-copy"
							:disabled="selectedRows.length === 0"
							@click="() => copyToExcel(selectedRows, 'selected')"
						>
							📋 Copy Selected for Excel
						</button>
					</div>

					<!-- Bulk CSV Exports -->
					<div class="export-buttons-grid">
						<button class="btn-sub-export" @click="exportFiltered">
							Export Filtered ({{ filteredRows.length }})
						</button>
						<button class="btn-sub-export" @click="exportAll">
							Export All ({{ totals.total }})
						</button>
						<button class="btn-sub-export btn-verified-export" @click="exportVerified">
							Export Verified in Master ({{ totals.matched }})
						</button>
						<button class="btn-sub-export btn-unmatched-export" @click="exportUnmatched">
							Export Unmatched ({{ totals.unmatched }})
						</button>
						<button class="btn-sub-export btn-valid-export" @click="exportValid">
							Export {{ formatStatus(true) }} ({{ totals.valid }})
						</button>
						<button class="btn-sub-export btn-invalid-export" @click="exportInvalid">
							Export {{ formatStatus(false) }} ({{ totals.invalid }})
						</button>
					</div>

					<button class="btn-copy-filtered" @click="() => copyToExcel(filteredRows, 'filtered')">
						📋 Copy All Visible/Filtered for Excel
					</button>
				</div>
			</div>
		</section>

		<!-- Data Preview Table with Search & Specific Selection -->
		<section class="panel table-panel" v-if="hasData">
			<div class="table-header-controls">
				<div class="table-title-wrap">
					<h2>Student Data Preview & Management</h2>
					<p>Primary match on <code>admissionNumber</code>. Check rows to export specific selections or use bulk selection shortcuts.</p>
				</div>

				<!-- Universal Search Input -->
				<div class="search-box-wrap">
					<span class="search-icon">🔍</span>
					<input
						type="text"
						class="global-search-input"
						v-model="globalSearch"
						placeholder="Search any name, admission no, email, status, reason…"
					/>
					<button
						v-if="globalSearch"
						type="button"
						class="clear-search-btn"
						@click="globalSearch = ''"
					>
						✕
					</button>
				</div>
			</div>

			<!-- Quick Filter Category Tabs -->
			<div class="filter-tabs">
				<button
					class="tab-btn"
					:class="{ active: activeTab === 'all' }"
					@click="activeTab = 'all'"
				>
					All Records ({{ totals.total }})
				</button>
				<button
					class="tab-btn tab-verified"
					:class="{ active: activeTab === 'verified' }"
					@click="activeTab = 'verified'"
				>
					Verified in Master ({{ totals.matched }})
				</button>
				<button
					class="tab-btn tab-unmatched"
					:class="{ active: activeTab === 'unmatched' }"
					@click="activeTab = 'unmatched'"
				>
					Unmatched in Master ({{ totals.unmatched }})
				</button>
				<button
					class="tab-btn tab-valid"
					:class="{ active: activeTab === 'valid' }"
					@click="activeTab = 'valid'"
				>
					{{ formatStatus(true).toUpperCase() }} ({{ totals.valid }})
				</button>
				<button
					class="tab-btn tab-invalid"
					:class="{ active: activeTab === 'invalid' }"
					@click="activeTab = 'invalid'"
				>
					{{ formatStatus(false).toUpperCase() }} ({{ totals.invalid }})
				</button>
				<button
					v-if="totals.discrepancies > 0"
					class="tab-btn tab-discrepancy"
					:class="{ active: activeTab === 'discrepancy' }"
					@click="activeTab = 'discrepancy'"
				>
					Name Discrepancies ({{ totals.discrepancies }})
				</button>
			</div>

			<!-- Excel-Level Selection Bar -->
			<div class="selection-action-bar">
				<div class="selection-status">
					<span class="selection-count">
						<strong>{{ selectedIds.size }}</strong> of <strong>{{ totals.total }}</strong> records selected
					</span>
					<span class="visible-count" v-if="filteredRows.length !== totals.total">
						(Showing {{ filteredRows.length }} filtered)
					</span>
				</div>
				<div class="selection-buttons">
					<button type="button" class="btn-sel" @click="selectAllFiltered">
						Select Filtered ({{ filteredRows.length }})
					</button>
					<button type="button" class="btn-sel" @click="selectAllTotal">
						Select All Total ({{ totals.total }})
					</button>
					<button type="button" class="btn-sel" @click="selectVerifiedMaster">
						Select Verified Master
					</button>
					<button type="button" class="btn-sel" @click="selectUnmatched">
						Select Unmatched
					</button>
					<button type="button" class="btn-sel" @click="selectValid">
						Select {{ formatStatus(true) }}
					</button>
					<button type="button" class="btn-sel" @click="selectInvalid">
						Select {{ formatStatus(false) }}
					</button>
					<button type="button" class="btn-sel" @click="invertSelection">
						Invert
					</button>
					<button
						type="button"
						class="btn-sel btn-sel-clear"
						:disabled="selectedIds.size === 0"
						@click="clearSelection"
					>
						Clear Selection
					</button>
				</div>
			</div>

			<div class="table-wrapper">
				<table>
					<thead>
						<tr>
							<th class="th-checkbox">
								<input
									type="checkbox"
									:checked="isAllFilteredSelected"
									:indeterminate="isSomeFilteredSelected"
									@change="toggleAllFilteredSelection"
									title="Select / Deselect all visible rows"
								/>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('name')">
									<span>Student Name</span>
									<span class="sort-indicator">{{ sortIndicator('name') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('admission_number')">
									<span>Admission Number</span>
									<span class="sort-indicator">{{ sortIndicator('admission_number') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('email')">
									<span>Email Address</span>
									<span class="sort-indicator">{{ sortIndicator('email') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('in_master')">
									<span>Master Match</span>
									<span class="sort-indicator">{{ sortIndicator('in_master') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('validation_status')">
									<span>Status Flag</span>
									<span class="sort-indicator">{{ sortIndicator('validation_status') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('reason_text')">
									<span>Validation & Null Reason</span>
									<span class="sort-indicator">{{ sortIndicator('reason_text') }}</span>
								</button>
							</th>
						</tr>
						<!-- Column Filter Row -->
						<tr class="filter-row">
							<th></th>
							<th><input class="filter-input" v-model="filters.name" placeholder="Filter name" /></th>
							<th><input class="filter-input" v-model="filters.admission_number" placeholder="Filter admission no" /></th>
							<th><input class="filter-input" v-model="filters.email" placeholder="Filter email" /></th>
							<th>
								<select class="filter-input" v-model="filters.in_master">
									<option value="">All</option>
									<option value="yes">Verified (Yes)</option>
									<option value="no">Unmatched (No)</option>
								</select>
							</th>
							<th>
								<select class="filter-input" v-model="filters.validation_status">
									<option value="">All statuses</option>
									<option value="true">{{ formatStatus(true) }}</option>
									<option value="false">{{ formatStatus(false) }}</option>
								</select>
							</th>
							<th><span class="filter-hint">Filters apply in real-time</span></th>
						</tr>
					</thead>
					<tbody>
						<tr
							v-for="row in displayRows"
							:key="row.admission_number"
							:class="{
								'row-selected': isRowSelected(row.admission_number),
								'row-invalid': !row.is_valid,
								'row-unmatched': !row.in_master,
							}"
						>
							<td class="td-checkbox">
								<input
									type="checkbox"
									:checked="isRowSelected(row.admission_number)"
									@change="() => toggleRowSelection(row.admission_number)"
								/>
							</td>
							<td>
								<div class="name-cell">
									<strong>{{ row.name || '—' }}</strong>
									<span
										v-if="row.name_mismatch"
										class="discrepancy-tag"
										:title="'Filtered: ' + row.filtered_name + ' | Master: ' + row.master_name"
									>
										⚠️ Filtered: {{ row.filtered_name }}
									</span>
								</div>
							</td>
							<td>
								<code class="adm-code">{{ row.admission_number }}</code>
							</td>
							<td>
								<span v-if="row.email" class="email-text">{{ row.email }}</span>
								<span v-else class="null-tag">null (empty)</span>
							</td>
							<td>
								<span
									class="badge-tag"
									:class="{
										'tag-yes': row.match_status === 'verified',
										'tag-warn': row.match_status === 'blank_email',
										'tag-no': row.match_status === 'unmatched',
									}"
								>
									{{
										row.match_status === 'verified'
											? '✓ Verified'
											: row.match_status === 'blank_email'
											? '⚠ Blank Email'
											: '✕ Unmatched'
									}}
								</span>
							</td>
							<td>
								<span class="status-badge" :class="row.is_valid ? 'valid' : 'invalid'">
									{{ row.validation_status }}
								</span>
							</td>
							<td>
								<div class="reason-cell">
									<span v-if="row.is_valid" class="reason-valid">✅ {{ row.reason_text }}</span>
									<span v-else class="reason-invalid">❌ {{ row.reason_text }}</span>
								</div>
							</td>
						</tr>
						<tr v-if="displayRows.length === 0">
							<td colspan="7" class="empty-table-cell">
								No records found matching the active search or filters.
							</td>
						</tr>
					</tbody>
				</table>
			</div>
		</section>
	</div>
</template>

