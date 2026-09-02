<script setup lang="ts">
import { computed, reactive, ref } from 'vue'
import Papa from 'papaparse'

type Mode = 'name' | 'phone' | 'auto'

interface ProcessedEntry {
	rowNumber: number
	original: string
	normalized: string
	isDuplicate: boolean
	occurrenceCount: number
	groupRowNumbers: number[]
	groupId: string
}

interface DuplicateGroup {
	groupId: string
	normalized: string
	representativeOriginal: string
	count: number
	rowNumbers: number[]
}

const rawInput = ref('')
const processedEntries = ref<ProcessedEntry[]>([])
const duplicateGroups = ref<DuplicateGroup[]>([])
const hasChecked = ref(false)
const isProcessing = ref(false)
const tableSearch = ref('')
const activeFilter = ref<'all' | 'duplicates' | 'unique'>('all')
const selectedGroupId = ref<string | null>(null)
const copyToast = ref('')
let toastTimer: any = null

const options = reactive({
	mode: 'auto' as Mode,
	ignoreCase: true,
	collapseSpaces: true,
	stripCountryCode: true,
	ignorePunctuation: false,
	skipBlankLines: true,
})

const SAMPLE_NAMES = `John Doe
Alice Smith
Bob Jones
john doe
Alice Smith
David Thomas
  JOHN   DOE  
Catherine Rose
Alice   Smith`

const SAMPLE_PHONES = `+91 98765 43210
9876543210
919876543210
+91 87654 32109
08765432109
7654321098
+91 (987) 654-3210
98765 43210
8765432109`

function detectModeFromInput(lines: string[]): 'name' | 'phone' {
	if (!lines.length) return 'name'
	let phoneLikeCount = 0
	const sample = lines.slice(0, 20)
	for (const line of sample) {
		const digits = line.replace(/\D/g, '')
		if (digits.length >= 7) {
			phoneLikeCount++
		}
	}
	return phoneLikeCount >= sample.length * 0.5 ? 'phone' : 'name'
}

function normalizePhone(raw: string): string {
	let digits = raw.replace(/\D/g, '')
	if (!digits) return raw.trim().toLowerCase()

	if (options.stripCountryCode) {
		// If 12 digits starting with 91 (India)
		if (digits.length === 12 && digits.startsWith('91')) {
			digits = digits.slice(2)
		}
		// If 11 digits starting with 1 (US/Canada) or 0 (trunk prefix)
		else if (digits.length === 11 && (digits.startsWith('1') || digits.startsWith('0'))) {
			digits = digits.slice(1)
		}
		// If longer than 10 digits, default to last 10 significant digits
		else if (digits.length > 10) {
			digits = digits.slice(-10)
		}
	}
	return digits
}

function normalizeName(raw: string): string {
	let text = raw.trim()
	if (options.ignoreCase) {
		text = text.toLowerCase()
	}
	if (options.collapseSpaces) {
		text = text.replace(/\s+/g, ' ')
	}
	if (options.ignorePunctuation) {
		text = text.replace(/[.,\/#!$%\^&\*;:{}=\-_`~()]/g, '')
	}
	return text
}

function normalizeValue(raw: string, effectiveMode: 'name' | 'phone'): string {
	if (effectiveMode === 'phone') {
		return normalizePhone(raw)
	}
	return normalizeName(raw)
}

const stats = computed(() => {
	const total = processedEntries.value.length
	const duplicates = processedEntries.value.filter((e) => e.isDuplicate).length
	const unique = total - duplicates
	const groups = duplicateGroups.value.length
	return { total, unique, duplicates, groups }
})

const filteredEntries = computed(() => {
	const q = tableSearch.value.trim().toLowerCase()
	return processedEntries.value.filter((entry) => {
		if (activeFilter.value === 'duplicates' && !entry.isDuplicate) return false
		if (activeFilter.value === 'unique' && entry.isDuplicate) return false
		if (selectedGroupId.value && entry.groupId !== selectedGroupId.value) return false

		if (q) {
			const matchOrig = entry.original.toLowerCase().includes(q)
			const matchNorm = entry.normalized.toLowerCase().includes(q)
			const matchRow = String(entry.rowNumber).includes(q)
			return matchOrig || matchNorm || matchRow
		}
		return true
	})
})

function checkDuplicates() {
	if (!rawInput.value.trim()) {
		processedEntries.value = []
		duplicateGroups.value = []
		hasChecked.value = true
		return
	}

	isProcessing.value = true
	selectedGroupId.value = null

	const rawLines = rawInput.value.split(/\r?\n/)
	const effectiveMode =
		options.mode === 'auto' ? detectModeFromInput(rawLines.filter((l) => l.trim())) : options.mode

	interface RawItem {
		rowNumber: number
		original: string
		normalized: string
	}

	const rawItems: RawItem[] = []
	rawLines.forEach((line, idx) => {
		const trimmed = line.trim()
		if (options.skipBlankLines && !trimmed) return
		rawItems.push({
			rowNumber: idx + 1,
			original: line,
			normalized: normalizeValue(line, effectiveMode),
		})
	})

	// Group by normalized value
	const map = new Map<string, { original: string; rowNumbers: number[] }>()
	for (const item of rawItems) {
		const existing = map.get(item.normalized)
		if (existing) {
			existing.rowNumbers.push(item.rowNumber)
		} else {
			map.set(item.normalized, {
				original: item.original.trim(),
				rowNumbers: [item.rowNumber],
			})
		}
	}

	// Create duplicate groups
	const groups: DuplicateGroup[] = []
	let groupIndex = 1
	for (const [normKey, data] of map.entries()) {
		if (data.rowNumbers.length > 1) {
			groups.push({
				groupId: `group-${groupIndex++}`,
				normalized: normKey,
				representativeOriginal: data.original,
				count: data.rowNumbers.length,
				rowNumbers: data.rowNumbers,
			})
		}
	}

	// Sort groups by occurrence count descending
	groups.sort((a, b) => b.count - a.count)
	duplicateGroups.value = groups

	// Create processed entries
	const entries: ProcessedEntry[] = rawItems.map((item) => {
		const groupData = map.get(item.normalized)
		const count = groupData ? groupData.rowNumbers.length : 1
		const isDup = count > 1
		const matchingGroup = groups.find((g) => g.normalized === item.normalized)

		return {
			rowNumber: item.rowNumber,
			original: item.original,
			normalized: item.normalized,
			isDuplicate: isDup,
			occurrenceCount: count,
			groupRowNumbers: groupData ? groupData.rowNumbers : [item.rowNumber],
			groupId: matchingGroup ? matchingGroup.groupId : '',
		}
	})

	processedEntries.value = entries
	hasChecked.value = true
	isProcessing.value = false
}

function loadSample(type: 'names' | 'phones') {
	rawInput.value = type === 'names' ? SAMPLE_NAMES : SAMPLE_PHONES
	if (type === 'names') {
		options.mode = 'name'
	} else {
		options.mode = 'phone'
	}
	checkDuplicates()
}

function clearAll() {
	rawInput.value = ''
	processedEntries.value = []
	duplicateGroups.value = []
	hasChecked.value = false
	selectedGroupId.value = null
	tableSearch.value = ''
}

function filterByGroup(groupId: string) {
	if (selectedGroupId.value === groupId) {
		selectedGroupId.value = null
	} else {
		selectedGroupId.value = groupId
		activeFilter.value = 'all'
	}
}

function exportCsv(duplicatesOnly: boolean = false) {
	const source = duplicatesOnly
		? processedEntries.value.filter((e) => e.isDuplicate)
		: processedEntries.value

	if (!source.length) return

	const payload = source.map((e) => ({
		'Row Number': e.rowNumber,
		'Original Value': e.original,
		'Normalized Value': e.normalized,
		Status: e.isDuplicate ? 'Duplicate' : 'Unique',
		Occurrences: e.occurrenceCount,
		'Duplicate Line Numbers': e.isDuplicate ? e.groupRowNumbers.join(', ') : '',
	}))

	const csv = Papa.unparse(payload)
	const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
	const url = URL.createObjectURL(blob)
	const link = document.createElement('a')
	link.href = url
	link.download = duplicatesOnly ? 'duplicate_records.csv' : 'all_checked_records.csv'
	link.click()
	URL.revokeObjectURL(url)
}

function copyToExcel() {
	if (!processedEntries.value.length) return

	const headers = ['Row', 'Original Value', 'Normalized Value', 'Status', 'Occurrences', 'Duplicate Rows']
	const lines = [
		headers.join('\t'),
		...processedEntries.value.map((e) =>
			[
				e.rowNumber,
				e.original.replace(/[\r\n\t]/g, ' '),
				e.normalized.replace(/[\r\n\t]/g, ' '),
				e.isDuplicate ? 'Duplicate' : 'Unique',
				e.occurrenceCount,
				e.isDuplicate ? e.groupRowNumbers.join(', ') : '',
			].join('\t')
		),
	]

	const tsv = lines.join('\n')
	navigator.clipboard.writeText(tsv).then(
		() => {
			copyToast.value = `📋 Copied ${processedEntries.value.length} rows to clipboard! Paste directly into Excel (Ctrl+V).`
			if (toastTimer) clearTimeout(toastTimer)
			toastTimer = setTimeout(() => {
				copyToast.value = ''
			}, 4000)
		},
		() => {
			copyToast.value = 'Failed to copy to clipboard.'
		}
	)
}
</script>

<template>
	<div class="duplicate-checker">
		<!-- Header Intro -->
		<section class="panel intro-panel">
			<div class="panel-header">
				<h2>Duplicate Checker for Names & Mobile Numbers</h2>
				<p>
					Paste a list of names or phone numbers (one per row). Automatically normalizes casing, whitespace, and country codes to identify exact duplicates.
				</p>
			</div>

			<!-- Options & Mode Bar -->
			<div class="dup-options-bar">
				<div class="mode-selector">
					<span class="mode-label">Mode:</span>
					<button
						type="button"
						class="btn-mode"
						:class="{ active: options.mode === 'auto' }"
						@click="options.mode = 'auto'"
					>
						✨ Auto-Detect
					</button>
					<button
						type="button"
						class="btn-mode"
						:class="{ active: options.mode === 'name' }"
						@click="options.mode = 'name'"
					>
						👤 Names & Text
					</button>
					<button
						type="button"
						class="btn-mode"
						:class="{ active: options.mode === 'phone' }"
						@click="options.mode = 'phone'"
					>
						📱 Mobile Numbers
					</button>
				</div>

				<!-- Normalization Settings -->
				<div class="norm-toggles">
					<label class="toggle-checkbox" title="Ignore differences in lowercase/uppercase (e.g. John Doe vs john doe)">
						<input type="checkbox" v-model="options.ignoreCase" />
						<span>Ignore Case</span>
					</label>
					<label class="toggle-checkbox" title="Collapse multiple spaces into one space">
						<input type="checkbox" v-model="options.collapseSpaces" />
						<span>Collapse Spaces</span>
					</label>
					<label
						class="toggle-checkbox"
						v-if="options.mode === 'phone' || options.mode === 'auto'"
						title="Ignore +91, 91, 0, +1 and punctuation like () and - in mobile numbers"
					>
						<input type="checkbox" v-model="options.stripCountryCode" />
						<span>Ignore Country Codes (+91/0) & Symbols</span>
					</label>
					<label class="toggle-checkbox" title="Ignore punctuation marks like dots and commas">
						<input type="checkbox" v-model="options.ignorePunctuation" />
						<span>Ignore Punctuation</span>
					</label>
				</div>
			</div>

			<!-- Textarea Input Area -->
			<div class="textarea-wrap">
				<div class="textarea-header">
					<span class="textarea-label">Input List (1 item per line or paste from Excel / Google Sheets):</span>
					<div class="sample-actions-inline">
						<button type="button" class="btn-micro-sample" @click="loadSample('names')">
							Load Sample Names
						</button>
						<button type="button" class="btn-micro-sample" @click="loadSample('phones')">
							Load Sample Mobile Numbers
						</button>
					</div>
				</div>
				<textarea
					v-model="rawInput"
					class="dup-textarea"
					rows="8"
					placeholder="Paste names or mobile numbers here...
Example:
John Doe
Alice Smith
+91 98765 43210
john doe
9876543210
Alice Smith"
				></textarea>
			</div>

			<div class="dup-actions">
				<button class="primary btn-check" :disabled="isProcessing || !rawInput.trim()" @click="checkDuplicates">
					{{ isProcessing ? 'Analyzing…' : '🔍 Check Duplicates' }}
				</button>
				<button class="btn-clear" :disabled="!rawInput && !hasChecked" @click="clearAll">
					Clear All
				</button>
			</div>
		</section>

		<!-- Toast Notification -->
		<div class="copy-toast" v-if="copyToast">
			{{ copyToast }}
		</div>

		<!-- Results Section -->
		<section class="panel results-panel" v-if="hasChecked">
			<div class="panel-header">
				<h2>Duplicate Analysis Results</h2>
				<p v-if="stats.duplicates > 0">
					Found <strong>{{ stats.duplicates }} duplicate entries</strong> across <strong>{{ stats.groups }} distinct duplicate group(s)</strong>.
				</p>
				<p v-else class="text-success">
					🎉 <strong>No duplicates found!</strong> All {{ stats.total }} entries are unique.
				</p>
			</div>

			<!-- Summary Stats Grid -->
			<div class="summary-grid dup-summary-grid">
				<div class="stat">
					<p class="stat-label">TOTAL ROWS</p>
					<p class="stat-value">{{ stats.total }}</p>
				</div>
				<div class="stat valid">
					<p class="stat-label">UNIQUE ITEMS</p>
					<p class="stat-value">{{ stats.unique }}</p>
				</div>
				<div class="stat" :class="stats.groups > 0 ? 'invalid' : 'valid'">
					<p class="stat-label">DUPLICATE GROUPS</p>
					<p class="stat-value">{{ stats.groups }}</p>
				</div>
				<div class="stat" :class="stats.duplicates > 0 ? 'invalid' : 'valid'">
					<p class="stat-label">DUPLICATE ENTRIES</p>
					<p class="stat-value">{{ stats.duplicates }}</p>
				</div>
			</div>

			<!-- Duplicate Groups Summary Breakdown (if duplicates exist) -->
			<div class="duplicate-groups-section" v-if="duplicateGroups.length > 0">
				<div class="dup-groups-header">
					<h3>Duplicate Groups Breakdown ({{ duplicateGroups.length }})</h3>
					<p>Click any group to filter the table below to that group's rows.</p>
				</div>

				<div class="dup-groups-grid">
					<div
						v-for="group in duplicateGroups"
						:key="group.groupId"
						class="dup-group-card"
						:class="{ active: selectedGroupId === group.groupId }"
						@click="filterByGroup(group.groupId)"
					>
						<div class="group-header">
							<span class="group-name">{{ group.representativeOriginal }}</span>
							<span class="group-badge">{{ group.count }} occurrences</span>
						</div>
						<div class="group-details">
							<span class="group-norm">Normalized: <code>{{ group.normalized }}</code></span>
							<span class="group-rows">Rows: {{ group.rowNumbers.map(r => '#' + r).join(', ') }}</span>
						</div>
					</div>
				</div>
			</div>

			<!-- Excel & Export Actions -->
			<div class="dup-export-bar">
				<div class="export-left">
					<button class="btn-excel-primary" @click="copyToExcel">
						📋 Copy Results for Excel (TSV)
					</button>
					<button class="btn-sub-export" @click="() => exportCsv(false)">
						📥 Export All as CSV
					</button>
					<button
						class="btn-sub-export btn-invalid-export"
						v-if="stats.duplicates > 0"
						@click="() => exportCsv(true)"
					>
						📥 Export Duplicates Only ({{ stats.duplicates }})
					</button>
				</div>
				<div class="export-right" v-if="selectedGroupId">
					<button class="btn-micro btn-reset-filter" @click="selectedGroupId = null">
						✕ Clear Group Filter
					</button>
				</div>
			</div>

			<!-- Results Table with Filter Tabs & Search -->
			<div class="dup-table-controls">
				<div class="filter-tabs">
					<button
						class="tab-btn"
						:class="{ active: activeFilter === 'all' && !selectedGroupId }"
						@click="activeFilter = 'all'; selectedGroupId = null"
					>
						All Rows ({{ stats.total }})
					</button>
					<button
						class="tab-btn tab-invalid"
						:class="{ active: activeFilter === 'duplicates' && !selectedGroupId }"
						@click="activeFilter = 'duplicates'; selectedGroupId = null"
					>
						Duplicates Only ({{ stats.duplicates }})
					</button>
					<button
						class="tab-btn tab-valid"
						:class="{ active: activeFilter === 'unique' && !selectedGroupId }"
						@click="activeFilter = 'unique'; selectedGroupId = null"
					>
						Unique Only ({{ stats.unique }})
					</button>
				</div>

				<div class="search-box-wrap">
					<span class="search-icon">🔍</span>
					<input
						type="text"
						class="global-search-input"
						v-model="tableSearch"
						placeholder="Search result table..."
					/>
					<button
						v-if="tableSearch"
						type="button"
						class="clear-search-btn"
						@click="tableSearch = ''"
					>
						✕
					</button>
				</div>
			</div>

			<div class="table-wrapper">
				<table>
					<thead>
						<tr>
							<th style="width: 70px;">Row #</th>
							<th>Original Input Value</th>
							<th>Normalized Key</th>
							<th>Status</th>
							<th>Occurrences</th>
							<th>Duplicate In Rows</th>
						</tr>
					</thead>
					<tbody>
						<tr
							v-for="entry in filteredEntries"
							:key="entry.rowNumber"
							:class="{ 'row-dup-highlight': entry.isDuplicate }"
						>
							<td><strong>#{{ entry.rowNumber }}</strong></td>
							<td>
								<span class="orig-value-text">{{ entry.original }}</span>
							</td>
							<td>
								<code class="norm-code">{{ entry.normalized }}</code>
							</td>
							<td>
								<span class="status-badge" :class="entry.isDuplicate ? 'invalid' : 'valid'">
									{{ entry.isDuplicate ? '⚠ Duplicate' : '✓ Unique' }}
								</span>
							</td>
							<td>
								<span class="occ-badge" :class="{ 'occ-dup': entry.occurrenceCount > 1 }">
									{{ entry.occurrenceCount }}x
								</span>
							</td>
							<td>
								<div class="group-row-chips" v-if="entry.isDuplicate">
									<span
										v-for="r in entry.groupRowNumbers"
										:key="r"
										class="row-chip"
										:class="{ 'current-row': r === entry.rowNumber }"
									>
										#{{ r }}
									</span>
								</div>
								<span v-else class="text-muted-sub">—</span>
							</td>
						</tr>
						<tr v-if="filteredEntries.length === 0">
							<td colspan="6" class="empty-table-cell">
								No rows matching the current filter.
							</td>
						</tr>
					</tbody>
				</table>
			</div>
		</section>
	</div>
</template>

