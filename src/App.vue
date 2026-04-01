<script setup lang="ts">
import { computed, reactive, ref } from 'vue'
import Papa from 'papaparse'

type ValidationStatus = 'valid' | 'invalid'

interface MasterRow {
	name: string
	admission_number: string
	email: string
}

interface FilteredRow {
	name: string
	admission_number: string
}

interface ProcessedRow {
	name: string
	admission_number: string
	email: string
	validation_status: ValidationStatus
}

type SortKey = 'name' | 'admission_number' | 'email' | 'validation_status'

const masterFile = ref<File | null>(null)
const filteredFile = ref<File | null>(null)
const processedRows = ref<ProcessedRow[]>([])
const isProcessing = ref(false)
const message = ref('')

const validationOptions = reactive({
	requiresAt: true,
	requiresDomain: false,
})

const columnSelection = reactive({
	name: true,
	admission_number: true,
	email: true,
	validation_status: true,
})

const filters = reactive({
	name: '',
	admission_number: '',
	email: '',
	validation_status: '' as '' | ValidationStatus,
})

const sortState = reactive({
	key: 'name' as SortKey,
	direction: 'asc' as 'asc' | 'desc',
})

const totals = computed(() => {
	const total = processedRows.value.length
	const valid = processedRows.value.filter((r) => r.validation_status === 'valid').length
	const invalid = total - valid
	return { total, valid, invalid }
})

const summaryText = computed(() => {
	if (!totals.value.total) return ''
	return `Out of ${totals.value.total} records, ${totals.value.valid} are verified and ready to export, and ${totals.value.invalid} are not validated.`
})

const hasData = computed(() => processedRows.value.length > 0)

const filteredRows = computed(() => {
	const nameFilter = filters.name.trim().toLowerCase()
	const admissionFilter = filters.admission_number.trim().toLowerCase()
	const emailFilter = filters.email.trim().toLowerCase()
	const statusFilter = filters.validation_status

	return processedRows.value.filter((row) => {
		const matchesName = !nameFilter || row.name.toLowerCase().includes(nameFilter)
		const matchesAdmission =
			!admissionFilter || row.admission_number.toLowerCase().includes(admissionFilter)
		const matchesEmail = !emailFilter || (row.email || '').toLowerCase().includes(emailFilter)
		const matchesStatus = !statusFilter || row.validation_status === statusFilter
		return matchesName && matchesAdmission && matchesEmail && matchesStatus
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

function normalizeId(id: string): string {
	return id?.trim().toLowerCase()
}

async function parseCsv<T extends object>(file: File): Promise<T[]> {
	return new Promise((resolve, reject) => {
		Papa.parse<T>(file, {
			header: true,
			skipEmptyLines: true,
			transformHeader: (h) => h.trim().toLowerCase(),
			dynamicTyping: false,
			complete: (results) => {
				const rows = (results.data as T[]).filter(Boolean)
				resolve(rows)
			},
			error: (err) => reject(err),
		})
	})
}

function computeValidationStatus(email: string): ValidationStatus {
	const trimmed = email?.trim() || ''
	if (!trimmed) return 'invalid'
	if (validationOptions.requiresAt && !trimmed.includes('@')) return 'invalid'
	if (validationOptions.requiresDomain && !trimmed.toLowerCase().includes('sjcetpalai.ac.in')) return 'invalid'
	return 'valid'
}

function revalidateExisting(): void {
	processedRows.value = processedRows.value.map((row) => ({
		...row,
		validation_status: computeValidationStatus(row.email),
	}))
}

async function processData() {
	if (!masterFile.value || !filteredFile.value) {
		message.value = 'Upload both Master Data and Filtered Students files.'
		return
	}
	isProcessing.value = true
	message.value = ''
	try {
		const [master, filtered] = await Promise.all([
			parseCsv<MasterRow>(masterFile.value),
			parseCsv<FilteredRow>(filteredFile.value),
		])

		const masterMap = new Map<string, MasterRow>()
		for (const row of master) {
			const id = normalizeId((row as any).admission_number)
			if (!id || masterMap.has(id)) continue
			masterMap.set(id, {
				name: (row as any).name?.trim() || '',
				admission_number: (row as any).admission_number?.trim() || '',
				email: (row as any).email?.trim() || '',
			})
		}

		const merged: ProcessedRow[] = []
		const seen = new Set<string>()
		for (const row of filtered) {
			const id = normalizeId((row as any).admission_number)
			if (!id || seen.has(id)) continue
			seen.add(id)
			const masterMatch = masterMap.get(id)
			const name = masterMatch?.name || (row as any).name?.trim() || ''
			const admission_number = masterMatch?.admission_number || (row as any).admission_number?.trim() || ''
			const email = masterMatch?.email || ''
			merged.push({
				name,
				admission_number,
				email,
				validation_status: computeValidationStatus(email),
			})
		}

		processedRows.value = merged
		message.value = merged.length
			? 'Data processed. Adjust validation toggles to update statuses.'
			: 'No matching records found after processing.'
	} catch (err: any) {
		message.value = `Error processing files: ${err?.message || err}`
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

function buildExportRows(source: ProcessedRow[]): any[] {
	const columns = Object.entries(columnSelection).filter(([, checked]) => checked)
	if (!columns.length) {
		message.value = 'Select at least one column to export.'
		return []
	}
	return source.map((row) => {
		const obj: Record<string, string> = {}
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
	const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
	const url = URL.createObjectURL(blob)
	const link = document.createElement('a')
	link.href = url
	link.download = filename
	link.click()
	URL.revokeObjectURL(url)
}

function exportAll() {
	exportCsv(processedRows.value, 'all_students.csv')
}

function exportValid() {
	const rows = processedRows.value.filter((r) => r.validation_status === 'valid')
	exportCsv(rows, 'validated_students.csv')
}

function exportInvalid() {
	const rows = processedRows.value.filter((r) => r.validation_status === 'invalid')
	exportCsv(rows, 'invalid_students.csv')
}

function exportDual() {
	const validRows = processedRows.value.filter((r) => r.validation_status === 'valid')
	const invalidRows = processedRows.value.filter((r) => r.validation_status === 'invalid')
	if (!validRows.length && !invalidRows.length) {
		message.value = 'No data available for dual export.'
		return
	}
	exportCsv(validRows, 'validated_students.csv')
	exportCsv(invalidRows, 'invalid_students.csv')
}

function toggleValidation(option: 'requiresAt' | 'requiresDomain') {
	validationOptions[option] = !validationOptions[option]
	if (hasData.value) revalidateExisting()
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
				<p class="eyebrow">Student Data Processor</p>
				<h1>Merge, validate, and export student records</h1>
				<p class="lede">Upload master and filtered CSVs, validate emails, preview results, and export exactly what you need.</p>
			</div>
			<div class="badge">Client-side • up to 5k rows</div>
		</header>

		<section class="panel uploads">
			<div class="panel-header">
				<h2>Upload CSV files</h2>
				<p>Use the expected headers: Master (name, admission_number, email) · Filtered (name, admission_number)</p>
			</div>
			<div class="upload-grid">
				<div
					class="dropzone"
					@drop="(e) => onDrop(e, 'master')"
					@dragover="onDragOver"
				>
					<div class="dropzone-inner">
						<p class="label">Master Data</p>
						<p class="hint">name, admission_number, email</p>
						<input type="file" accept=".csv" @change="(e) => onFilesSelected((e.target as HTMLInputElement).files, 'master')" />
						<p class="filename">{{ masterFile?.name || 'No file selected' }}</p>
					</div>
				</div>

				<div
					class="dropzone"
					@drop="(e) => onDrop(e, 'filtered')"
					@dragover="onDragOver"
				>
					<div class="dropzone-inner">
						<p class="label">Filtered Students</p>
						<p class="hint">name, admission_number</p>
						<input type="file" accept=".csv" @change="(e) => onFilesSelected((e.target as HTMLInputElement).files, 'filtered')" />
						<p class="filename">{{ filteredFile?.name || 'No file selected' }}</p>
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

		<section class="panel options" v-if="hasData">
			<div class="options-grid">
				<div>
					<h3>Validation</h3>
					<label class="checkbox">
						<input type="checkbox" :checked="validationOptions.requiresAt" @change="() => toggleValidation('requiresAt')" />
						<span>Email contains "@"</span>
					</label>
					<label class="checkbox">
						<input type="checkbox" :checked="validationOptions.requiresDomain" @change="() => toggleValidation('requiresDomain')" />
						<span>Email contains domain "sjcetpalai.ac.in"</span>
					</label>
				</div>

				<div>
					<h3>Columns to export</h3>
					<div class="columns">
						<label class="checkbox" v-for="(checked, key) in columnSelection" :key="key">
							<input type="checkbox" :checked="checked" @change="() => toggleColumn(key as any)" />
							<span>{{ key }}</span>
						</label>
					</div>
				</div>

				<div>
					<h3>Export</h3>
					<div class="export-buttons">
						<button @click="exportAll">Export All</button>
						<button @click="exportValid">Export Valid</button>
						<button @click="exportInvalid">Export Invalid</button>
						<button class="ghost" @click="exportDual">Export Valid + Invalid</button>
					</div>
				</div>
			</div>
		</section>

		<section class="panel summary" v-if="hasData">
			<div class="summary-grid">
				<div class="stat">
					<p class="stat-label">Total</p>
					<p class="stat-value">{{ totals.total }}</p>
				</div>
				<div class="stat valid">
					<p class="stat-label">Valid</p>
					<p class="stat-value">{{ totals.valid }}</p>
				</div>
				<div class="stat invalid">
					<p class="stat-label">Invalid</p>
					<p class="stat-value">{{ totals.invalid }}</p>
				</div>
			</div>
			<p class="summary-text">{{ summaryText }}</p>
		</section>

		<section class="panel table-panel" v-if="hasData">
			<div class="panel-header">
				<h2>Data preview</h2>
				<p>Rows update as you toggle validation rules.</p>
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
									<span>Admission Number</span>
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
								<button class="sort-button" type="button" @click="setSort('validation_status')">
									<span>Status</span>
									<span class="sort-indicator">{{ sortIndicator('validation_status') }}</span>
								</button>
							</th>
						</tr>
						<tr class="filter-row">
							<th><input class="filter-input" v-model="filters.name" placeholder="Filter name" /></th>
							<th><input class="filter-input" v-model="filters.admission_number" placeholder="Filter admission" /></th>
							<th><input class="filter-input" v-model="filters.email" placeholder="Filter email" /></th>
							<th>
								<select class="filter-input" v-model="filters.validation_status">
									<option value="">All statuses</option>
									<option value="valid">Valid</option>
									<option value="invalid">Invalid</option>
								</select>
							</th>
						</tr>
					</thead>
					<tbody>
						<tr v-for="row in displayRows" :key="row.admission_number">
							<td>{{ row.name }}</td>
							<td>{{ row.admission_number }}</td>
							<td>{{ row.email || '—' }}</td>
							<td><span class="status-badge" :class="row.validation_status">{{ row.validation_status }}</span></td>
						</tr>
					</tbody>
				</table>
			</div>
		</section>
	</div>
</template>
