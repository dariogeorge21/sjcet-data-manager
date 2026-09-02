<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'
import Papa from 'papaparse'

type StatusFormat = 'boolean' | 'boolean-upper' | 'text'

interface ProcessedRow {
	name: string
	admission_number: string
	email: string
	in_master: boolean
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
Catherine Rose,SJCET2023003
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
const diagnostic = ref<DiagnosticReport | null>(null)

const statusFormat = ref<StatusFormat>('boolean')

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
	validation_status: true,
	is_valid: false,
	in_master: false,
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
	key: 'name' as SortKey,
	direction: 'asc' as 'asc' | 'desc',
})

const totals = computed(() => {
	const total = processedRows.value.length
	const valid = processedRows.value.filter((r) => r.is_valid).length
	const invalid = total - valid
	const unmatched = processedRows.value.filter((r) => !r.in_master).length
	const emptyEmail = processedRows.value.filter((r) => r.in_master && !r.email).length
	return { total, valid, invalid, unmatched, emptyEmail }
})

const summaryText = computed(() => {
	if (!totals.value.total) return ''
	const statusLabelValid = statusFormat.value === 'boolean' ? 'true (valid)' : statusFormat.value === 'boolean-upper' ? 'TRUE (valid)' : 'valid'
	const statusLabelInvalid = statusFormat.value === 'boolean' ? 'false (invalid)' : statusFormat.value === 'boolean-upper' ? 'FALSE (invalid)' : 'invalid'
	return `Out of ${totals.value.total} records, ${totals.value.valid} are flagged as ${statusLabelValid}, and ${totals.value.invalid} are flagged as ${statusLabelInvalid}.`
})

const hasData = computed(() => processedRows.value.length > 0)

const filteredRows = computed(() => {
	const nameFilter = filters.name.trim().toLowerCase()
	const admissionFilter = filters.admission_number.trim().toLowerCase()
	const emailFilter = filters.email.trim().toLowerCase()
	const statusFilter = filters.validation_status.trim().toLowerCase()
	const masterFilter = filters.in_master

	return processedRows.value.filter((row) => {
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

function normalizeId(id: any): string {
	if (id === null || id === undefined) return ''
	return String(id).trim().toLowerCase()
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

async function processData() {
	if (!masterFile.value || !filteredFile.value) {
		message.value = 'Please select both Master Data and Filtered Students CSV files.'
		return
	}
	isProcessing.value = true
	message.value = ''
	diagnostic.value = null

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
			if (inMaster) {
				matchedCount++
				if (!masterMatch?.email) emptyEmailCount++
			} else {
				unmatchedCount++
			}

			const name = masterMatch?.name || (filteredNameKey && row[filteredNameKey] ? String(row[filteredNameKey]).trim() : '')
			const admission_number = masterMatch?.admission_number || String(rawAdm).trim()
			const email = masterMatch?.email || ''

			const evaluated = evaluateRowValidation(email, inMaster)

			merged.push({
				name,
				admission_number,
				email,
				in_master: inMaster,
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
			warnings,
			errors,
		}

		processedRows.value = merged
		message.value = merged.length
			? `Successfully processed ${merged.length} records. (${validCount} ${formatStatus(true)}, ${invalidCount} ${formatStatus(false)})`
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

function exportAll() {
	exportCsv(processedRows.value, 'all_students.csv')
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

function exportDual() {
	const validRows = processedRows.value.filter((r) => r.is_valid)
	const invalidRows = processedRows.value.filter((r) => !r.is_valid)
	if (!validRows.length && !invalidRows.length) {
		message.value = 'No data available for export.'
		return
	}
	const validName = statusFormat.value === 'boolean' ? 'true_students.csv' : 'validated_students.csv'
	const invalidName = statusFormat.value === 'boolean' ? 'false_students.csv' : 'invalid_students.csv'
	exportCsv(validRows, validName)
	exportCsv(invalidRows, invalidName)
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
	<div class="app">
		<header class="header">
			<div>
				<p class="eyebrow">SJCET Data Manager</p>
				<h1>Merge, Validate & Export Student Records</h1>
				<p class="lede">
					Upload Master and Filtered CSVs, flag validations with boolean true/false conditions, inspect null/missing data diagnostics, and export cleanly.
				</p>
			</div>
			<div class="badge">Client-side • Fast & Secure</div>
		</header>

		<!-- Sample Data Section -->
		<section class="panel sample-section">
			<div class="sample-header">
				<div>
					<h2 class="sample-title">Download Samples & Quick Demo</h2>
					<p class="sample-desc">Need sample CSV templates? Download them below or load test data in 1-click.</p>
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
				<p>Headers are automatically matched (e.g. name, admission_number/adm_no/roll_no, email/mail)</p>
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
						<p class="hint">Contains: name, admission_number, email</p>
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
						<p class="hint">Contains: name, admission_number</p>
						<input type="file" accept=".csv" @change="(e) => onFilesSelected((e.target as HTMLInputElement).files, 'filtered')" />
						<p class="filename">{{ filteredFile?.name || 'Drag & drop or browse .csv' }}</p>
					</div>
				</div>
			</div>

			<div class="actions">
				<button class="primary" :disabled="isProcessing" @click="processData">
					{{ isProcessing ? 'Processing…' : 'Process Data' }}
				</button>
				<p class="message" v-if="message">{{ message }}</p>
			</div>
		</section>

		<!-- Diagnostic Analysis (Explaining why data is null or empty) -->
		<section class="panel diagnostic-panel" v-if="diagnostic">
			<div class="panel-header">
				<h2>Processing & Null Diagnostics</h2>
				<p>Detailed report explaining matched rows, unmatched records, and why data fields are null or invalid.</p>
			</div>

			<!-- Errors (if any) -->
			<div class="diagnostic-errors" v-if="diagnostic.errors.length > 0">
				<div class="diagnostic-error-item" v-for="(err, idx) in diagnostic.errors" :key="'err-' + idx">
					<strong>❌ Error:</strong> {{ err }}
				</div>
			</div>

			<!-- Warnings / Null reasons -->
			<div class="diagnostic-warnings" v-if="diagnostic.warnings.length > 0">
				<div class="diagnostic-warning-item" v-for="(warn, idx) in diagnostic.warnings" :key="'warn-' + idx">
					<span class="warn-icon">⚠️</span>
					<span>{{ warn }}</span>
				</div>
			</div>

			<!-- Overview Metrics -->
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
					<span class="diag-title">Matched in Master</span>
					<span class="diag-val">{{ diagnostic.matchedCount }}</span>
					<span class="diag-sub">Found student records</span>
				</div>
				<div class="diag-card" :class="{ 'card-warn': diagnostic.unmatchedCount > 0 }">
					<span class="diag-title">Unmatched (Null Email)</span>
					<span class="diag-val">{{ diagnostic.unmatchedCount }}</span>
					<span class="diag-sub">Not found in master file</span>
				</div>
				<div class="diag-card" :class="{ 'card-warn': diagnostic.emptyEmailCount > 0 }">
					<span class="diag-title">Blank Master Emails</span>
					<span class="diag-val">{{ diagnostic.emptyEmailCount }}</span>
					<span class="diag-sub">Empty email column</span>
				</div>
			</div>
		</section>

		<!-- Validation Controls & Configuration -->
		<section class="panel options" v-if="hasData">
			<div class="options-grid">
				<!-- Validation Conditions -->
				<div class="option-col">
					<div class="col-title-row">
						<h3>Validation Conditions</h3>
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
						<span>Must match Master Record (Flag true if present)</span>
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
						<span>Email must contain domain:</span>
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
						<span class="format-label">Status Flag Format:</span>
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

				<!-- Export Actions -->
				<div class="option-col">
					<div class="col-title-row">
						<h3>Export Filtered CSV</h3>
					</div>
					<div class="export-buttons">
						<button @click="exportAll">Export All ({{ totals.total }})</button>
						<button class="btn-valid-export" @click="exportValid">
							Export {{ formatStatus(true) }} ({{ totals.valid }})
						</button>
						<button class="btn-invalid-export" @click="exportInvalid">
							Export {{ formatStatus(false) }} ({{ totals.invalid }})
						</button>
						<button class="ghost" @click="exportDual">Export Both Files Separately</button>
					</div>
				</div>
			</div>
		</section>

		<!-- Totals & Stats -->
		<section class="panel summary" v-if="hasData">
			<div class="summary-grid">
				<div class="stat">
					<p class="stat-label">Total Records</p>
					<p class="stat-value">{{ totals.total }}</p>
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

		<!-- Data Preview Table with Diagnostic Reason Column -->
		<section class="panel table-panel" v-if="hasData">
			<div class="panel-header">
				<h2>Data Preview & Status Breakdown</h2>
				<p>Toggle any validation condition above to update live flags and diagnostic reasons.</p>
			</div>
			<div class="table-wrapper">
				<table>
					<thead>
						<tr>
							<th>
								<button class="sort-button" type="button" @click="setSort('name')">
									<span>Name</span>
									<span class="sort-indicator">{{ sortIndicator('name') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('admission_number')">
									<span>Admission No</span>
									<span class="sort-indicator">{{ sortIndicator('admission_number') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('email')">
									<span>Email</span>
									<span class="sort-indicator">{{ sortIndicator('email') }}</span>
								</button>
							</th>
							<th>
								<button class="sort-button" type="button" @click="setSort('in_master')">
									<span>In Master?</span>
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
						<tr class="filter-row">
							<th><input class="filter-input" v-model="filters.name" placeholder="Filter name" /></th>
							<th><input class="filter-input" v-model="filters.admission_number" placeholder="Filter admission" /></th>
							<th><input class="filter-input" v-model="filters.email" placeholder="Filter email" /></th>
							<th>
								<select class="filter-input" v-model="filters.in_master">
									<option value="">All</option>
									<option value="yes">In Master (Yes)</option>
									<option value="no">Not In Master (No)</option>
								</select>
							</th>
							<th>
								<select class="filter-input" v-model="filters.validation_status">
									<option value="">All statuses</option>
									<option value="true">{{ formatStatus(true) }}</option>
									<option value="false">{{ formatStatus(false) }}</option>
								</select>
							</th>
							<th><span class="filter-hint">Shows why field is null or status is false</span></th>
						</tr>
					</thead>
					<tbody>
						<tr v-for="row in displayRows" :key="row.admission_number" :class="{ 'row-invalid': !row.is_valid }">
							<td><strong>{{ row.name || '—' }}</strong></td>
							<td><code>{{ row.admission_number }}</code></td>
							<td>
								<span v-if="row.email">{{ row.email }}</span>
								<span v-else class="null-tag">null (empty)</span>
							</td>
							<td>
								<span class="badge-tag" :class="row.in_master ? 'tag-yes' : 'tag-no'">
									{{ row.in_master ? 'Yes' : 'No (Null match)' }}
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
					</tbody>
				</table>
			</div>
		</section>
	</div>
</template>
