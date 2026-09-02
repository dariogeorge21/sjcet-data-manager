<script setup lang="ts">
import { ref } from 'vue'
import StudentDataManager from './components/StudentDataManager.vue'
import DuplicateChecker from './components/DuplicateChecker.vue'

type ActiveService = 'manager' | 'duplicates'
const activeService = ref<ActiveService>('manager')
</script>

<template>
	<div class="app">
		<!-- Top Application Header & Navigation Bar -->
		<header class="app-top-header">
			<div class="brand-section">
				<div class="brand-badge">SJCET UTILITIES</div>
				<h1 class="main-app-title">Data Management & Validation Suite</h1>
			</div>

			<!-- Service Navigation Tabs -->
			<nav class="service-nav">
				<button
					type="button"
					class="nav-tab-btn"
					:class="{ active: activeService === 'manager' }"
					@click="activeService = 'manager'"
				>
					<span class="nav-icon">📊</span>
					<div class="nav-label-wrap">
						<span class="nav-title">Student Data Manager</span>
						<span class="nav-sub">CSV Merge, Master Match & Export</span>
					</div>
				</button>

				<button
					type="button"
					class="nav-tab-btn"
					:class="{ active: activeService === 'duplicates' }"
					@click="activeService = 'duplicates'"
				>
					<span class="nav-icon">🔍</span>
					<div class="nav-label-wrap">
						<div class="title-badge-row">
							<span class="nav-title">Duplicate Checker</span>
							<span class="new-pill">New</span>
						</div>
						<span class="nav-sub">Names & Mobile Numbers Row-by-Row</span>
					</div>
				</button>
			</nav>
		</header>

		<!-- Main Active Service Body -->
		<main class="service-content">
			<StudentDataManager v-if="activeService === 'manager'" />
			<DuplicateChecker v-else-if="activeService === 'duplicates'" />
		</main>
	</div>
</template>
