<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import ivaLogo from './favicon-borda.png'
import CustomSelect from './components/CustomSelect.vue'

const STORAGE_KEY = 'iva-manager-v01'
const SIDEBAR_STATE_KEY = 'iva-manager-sidebar'
const SIDEBAR_DEFAULT = 248
const SIDEBAR_MIN = 200
const SIDEBAR_MAX = 380
const SIDEBAR_COLLAPSED = 68
const SIDEBAR_SNAP_COLLAPSE = 140

function loadSidebarState() {
  try {
    const saved = JSON.parse(localStorage.getItem(SIDEBAR_STATE_KEY) || '{}')
    const width = Number(saved.width)
    return {
      collapsed: Boolean(saved.collapsed),
      width: Number.isFinite(width) ? Math.min(SIDEBAR_MAX, Math.max(SIDEBAR_MIN, width)) : SIDEBAR_DEFAULT,
    }
  } catch {
    return { collapsed: false, width: SIDEBAR_DEFAULT }
  }
}

const initialSidebar = loadSidebarState()
const sidebarCollapsed = ref(initialSidebar.collapsed)
const sidebarWidth = ref(initialSidebar.width)
const isResizingSidebar = ref(false)
const currentSidebarWidth = computed(() => (sidebarCollapsed.value ? SIDEBAR_COLLAPSED : sidebarWidth.value))

watch([sidebarCollapsed, sidebarWidth], ([collapsed, width]) => {
  try {
    localStorage.setItem(SIDEBAR_STATE_KEY, JSON.stringify({ collapsed, width }))
  } catch { /* ignore storage quota errors */ }
})

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
}
function resetSidebarWidth() {
  sidebarCollapsed.value = false
  sidebarWidth.value = SIDEBAR_DEFAULT
}
function onSidebarResizeMove(event) {
  if (!isResizingSidebar.value) return
  const x = event.clientX
  if (x < SIDEBAR_SNAP_COLLAPSE) {
    sidebarCollapsed.value = true
  } else {
    sidebarCollapsed.value = false
    sidebarWidth.value = Math.min(SIDEBAR_MAX, Math.max(SIDEBAR_MIN, Math.round(x)))
  }
}
function stopSidebarResize() {
  if (!isResizingSidebar.value) return
  isResizingSidebar.value = false
  document.body.style.cursor = ''
  document.body.style.userSelect = ''
  window.removeEventListener('pointermove', onSidebarResizeMove)
  window.removeEventListener('pointerup', stopSidebarResize)
  window.removeEventListener('pointercancel', stopSidebarResize)
}
function startSidebarResize(event) {
  if (window.innerWidth <= 760) return
  event.preventDefault()
  isResizingSidebar.value = true
  document.body.style.cursor = 'col-resize'
  document.body.style.userSelect = 'none'
  window.addEventListener('pointermove', onSidebarResizeMove)
  window.addEventListener('pointerup', stopSidebarResize)
  window.addEventListener('pointercancel', stopSidebarResize)
}
onBeforeUnmount(stopSidebarResize)
const activeView = ref('dashboard')
const search = ref('')
const projectFilter = ref('todos')
const statusFilter = ref('todas')
const showTaskForm = ref(false)
const editingTaskId = ref(null)
const toast = ref('')
const taskForm = ref(emptyTask())
const fileInput = ref(null)

function emptyTask() {
  return { title: '', projectId: 'iva', priority: 'P2', status: 'pendente', dueDate: '', notes: '' }
}

const initialData = {
  projects: [
    { id: 'tray', name: 'Preparação para parceria Tray', category: 'Comercial', status: 'ativo', description: 'Preparar a IVA para a reunião de parceria.' },
    { id: 'iva', name: 'Gestão interna IVA', category: 'Interno', status: 'ativo', description: 'Organização, serviços, precificação e processos.' },
    { id: 'glauce', name: 'Site da Glauce', category: 'Cliente', status: 'planejado', description: 'Levantar escopo e organizar próximas etapas.' },
    { id: 'disk', name: 'Disk Diarista e Passe Bem', category: 'Cliente', status: 'ativo', description: 'Sistema de gestão e cadastro.' },
    { id: 'step', name: 'Step by Step Solutions', category: 'Cliente', status: 'planejado', description: 'Site para profissional de instalação de pisos nos EUA.' },
    { id: 'rotine', name: 'Rotine Master', category: 'Produto próprio', status: 'pausado', description: 'Projeto próprio para retomada futura.' },
  ],
  tasks: [
    { id: crypto.randomUUID(), title: 'Preparar apresentação institucional da IVA', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Finalizar especificação dos serviços', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Revisar tabela de preços', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Organizar portfólio', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Preparar roteiro e perguntas da reunião', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Estudar programas Tray Partners e Bagy', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Pesquisar participantes da reunião', projectId: 'tray', priority: 'P0', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Organizar documentos internos da IVA', projectId: 'iva', priority: 'P1', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Levantar escopo e próximas etapas', projectId: 'glauce', priority: 'P2', status: 'pendente', dueDate: '', notes: 'Site da Glauce.' },
    { id: crypto.randomUUID(), title: 'Levantar situação do sistema de cadastro', projectId: 'disk', priority: 'P2', status: 'pendente', dueDate: '', notes: '' },
    { id: crypto.randomUUID(), title: 'Consolidar escopo do site', projectId: 'step', priority: 'P2', status: 'pendente', dueDate: '', notes: 'Step by Step Solutions.' },
    { id: crypto.randomUUID(), title: 'Registrar pendências para retomada futura', projectId: 'rotine', priority: 'P3', status: 'pendente', dueDate: '', notes: '' },
  ],
  weeklyFocus: [
    { id: crypto.randomUUID(), title: 'Avançar na preparação comercial para a Tray', done: false },
    { id: crypto.randomUUID(), title: 'Organizar documentação e precificação', done: false },
    { id: crypto.randomUUID(), title: 'Mapear os próximos passos dos demais projetos', done: false },
  ],
  updatedAt: new Date().toISOString(),
}

function loadData() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (!saved) return structuredClone(initialData)
    const parsed = JSON.parse(saved)
    return { ...structuredClone(initialData), ...parsed }
  } catch {
    return structuredClone(initialData)
  }
}

const data = ref(loadData())
watch(data, (value) => {
  value.updatedAt = new Date().toISOString()
  localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
}, { deep: true })

const pendingTasks = computed(() => data.value.tasks.filter(t => t.status !== 'concluida'))
const completedTasks = computed(() => data.value.tasks.filter(t => t.status === 'concluida'))
const trayTasks = computed(() => data.value.tasks.filter(t => t.projectId === 'tray'))
const trayDone = computed(() => trayTasks.value.filter(t => t.status === 'concluida').length)
const trayProgress = computed(() => trayTasks.value.length ? Math.round(trayDone.value / trayTasks.value.length * 100) : 0)
const filteredTasks = computed(() => data.value.tasks.filter(task => {
  const matchesSearch = `${task.title} ${task.notes}`.toLowerCase().includes(search.value.toLowerCase())
  const matchesProject = projectFilter.value === 'todos' || task.projectId === projectFilter.value
  const matchesStatus = statusFilter.value === 'todas' || (statusFilter.value === 'pendentes' ? task.status !== 'concluida' : task.status === 'concluida')
  return matchesSearch && matchesProject && matchesStatus
}).sort((a, b) => priorityRank(a.priority) - priorityRank(b.priority)))

function priorityRank(priority) { return ({ P0: 0, P1: 1, P2: 2, P3: 3 })[priority] ?? 4 }
function projectName(id) { return data.value.projects.find(p => p.id === id)?.name ?? 'Sem projeto' }
function priorityClass(priority) { return `priority-${priority.toLowerCase()}` }
function notify(message) {
  toast.value = message
  window.clearTimeout(notify.timer)
  notify.timer = window.setTimeout(() => toast.value = '', 2600)
}
function openNewTask() {
  editingTaskId.value = null
  taskForm.value = emptyTask()
  showTaskForm.value = true
}
function editTask(task) {
  editingTaskId.value = task.id
  taskForm.value = { ...task }
  showTaskForm.value = true
}
function saveTask() {
  if (!taskForm.value.title.trim()) return
  if (editingTaskId.value) {
    const index = data.value.tasks.findIndex(t => t.id === editingTaskId.value)
    if (index >= 0) data.value.tasks[index] = { ...taskForm.value, title: taskForm.value.title.trim() }
    notify('Tarefa atualizada.')
  } else {
    data.value.tasks.unshift({ ...taskForm.value, id: crypto.randomUUID(), title: taskForm.value.title.trim() })
    notify('Tarefa adicionada.')
  }
  showTaskForm.value = false
}
function toggleTask(task) {
  task.status = task.status === 'concluida' ? 'pendente' : 'concluida'
}
function deleteTask(task) {
  if (!confirm(`Excluir a tarefa “${task.title}”?`)) return
  data.value.tasks = data.value.tasks.filter(t => t.id !== task.id)
  notify('Tarefa excluída.')
}
function addWeeklyItem() {
  const title = prompt('Qual é a entrega ou foco desta semana?')
  if (title?.trim()) data.value.weeklyFocus.push({ id: crypto.randomUUID(), title: title.trim(), done: false })
}
function removeWeeklyItem(item) {
  data.value.weeklyFocus = data.value.weeklyFocus.filter(i => i.id !== item.id)
}
function exportBackup() {
  const blob = new Blob([JSON.stringify(data.value, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `iva-manager-backup-${new Date().toISOString().slice(0, 10)}.json`
  link.click()
  URL.revokeObjectURL(url)
  notify('Backup exportado.')
}
function importBackup(event) {
  const file = event.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const parsed = JSON.parse(reader.result)
      if (!Array.isArray(parsed.tasks) || !Array.isArray(parsed.projects)) throw new Error('Formato inválido')
      if (!confirm('Importar este backup substituirá os dados atuais neste navegador. Continuar?')) return
      data.value = { ...structuredClone(initialData), ...parsed }
      notify('Backup importado com sucesso.')
    } catch {
      alert('Não foi possível importar. Verifique se o arquivo é um backup válido do IVA Manager.')
    } finally { event.target.value = '' }
  }
  reader.readAsText(file)
}
function resetData() {
  if (!confirm('Isso apagará os dados deste navegador e restaurará os dados iniciais. Deseja continuar?')) return
  data.value = structuredClone(initialData)
  notify('Dados iniciais restaurados.')
}
const projectFilterOptions = computed(() => [
  { value: 'todos', label: 'Todos os projetos' },
  ...data.value.projects.map(p => ({ value: p.id, label: p.name })),
])
const projectOptions = computed(() =>
  data.value.projects.map(p => ({ value: p.id, label: p.name }))
)
const statusFilterOptions = [
  { value: 'todas', label: 'Todos os status' },
  { value: 'pendentes', label: 'Pendentes' },
  { value: 'concluidas', label: 'Concluídas' },
]
const statusOptions = [
  { value: 'pendente', label: 'Pendente' },
  { value: 'concluida', label: 'Concluída' },
]
const priorityOptions = [
  { value: 'P0', label: 'P0 · Crítica', dot: '#ff8799' },
  { value: 'P1', label: 'P1 · Alta', dot: '#ffc46e' },
  { value: 'P2', label: 'P2 · Normal', dot: '#80b9ff' },
  { value: 'P3', label: 'P3 · Baixa', dot: '#a2adbd' },
]
const todayLabel = new Intl.DateTimeFormat('pt-BR', { weekday: 'long', day: '2-digit', month: 'long', year: 'numeric' }).format(new Date())
const lastUpdated = computed(() => new Date(data.value.updatedAt).toLocaleString('pt-BR', { dateStyle: 'short', timeStyle: 'short' }))
onMounted(() => { document.title = 'IVA Manager | Gestão operacional' })
</script>

<template>
  <div class="app-shell" :class="{ 'sidebar-collapsed': sidebarCollapsed, 'is-resizing': isResizingSidebar }" :style="{ '--sidebar-w': `${currentSidebarWidth}px` }">
    <aside class="sidebar">
      <button type="button" class="sidebar-toggle" :aria-label="sidebarCollapsed ? 'Expandir menu' : 'Recolher menu'" :title="sidebarCollapsed ? 'Expandir menu' : 'Recolher menu'" @pointerdown.stop @click="toggleSidebar">
        <i :class="sidebarCollapsed ? 'bi bi-chevron-right' : 'bi bi-chevron-left'"></i>
      </button>
      <div class="sidebar-resizer" role="separator" aria-orientation="vertical" title="Arraste para ajustar a largura (duplo clique restaura)" @pointerdown="startSidebarResize" @dblclick="resetSidebarWidth"></div>
      <a class="brand" href="#" title="IVA Sites" @click.prevent="activeView = 'dashboard'">
        <img class="brand-mark" :src="ivaLogo" alt="Logo IVA" />
        <span class="brand-text"><strong>IVA SITES</strong><small>GESTÃO OPERACIONAL</small></span>
      </a>
      <div class="sidebar-label">WORKSPACE</div>
      <nav class="nav-menu">
        <button :class="{ active: activeView === 'dashboard' }" title="Visão geral" @click="activeView = 'dashboard'"><i class="bi bi-grid-1x2"></i><span class="nav-label">Visão geral</span></button>
        <button :class="{ active: activeView === 'tasks' }" title="Tarefas" @click="activeView = 'tasks'"><i class="bi bi-check2-square"></i><span class="nav-label">Tarefas</span><span class="nav-count">{{ pendingTasks.length }}</span></button>
        <button :class="{ active: activeView === 'projects' }" title="Projetos" @click="activeView = 'projects'"><i class="bi bi-kanban"></i><span class="nav-label">Projetos</span></button>
        <button :class="{ active: activeView === 'week' }" title="Planejamento semanal" @click="activeView = 'week'"><i class="bi bi-calendar3"></i><span class="nav-label">Planejamento semanal</span></button>
      </nav>
      <div class="sidebar-bottom">
        <div class="storage-note" title="Armazenamento local — Dados salvos neste navegador"><i class="bi bi-hdd"></i><span class="storage-text"><strong>Armazenamento local</strong><small>Dados salvos neste navegador</small></span></div>
        <div class="sidebar-version">IVA Gestão Interna <span>v0.1.0</span></div>
      </div>
    </aside>

    <main class="main-area">
      <header class="topbar">
        <div class="breadcrumb-label">IVA <span>/</span> {{ activeView === 'dashboard' ? 'Visão geral' : activeView === 'tasks' ? 'Tarefas' : activeView === 'projects' ? 'Projetos' : 'Planejamento semanal' }}</div>
        <div class="topbar-actions">
          <button class="btn btn-outline-secondary btn-sm" @click="fileInput?.click()"><i class="bi bi-upload me-1"></i> Importar</button>
          <button class="btn btn-outline-secondary btn-sm" @click="exportBackup"><i class="bi bi-download me-1"></i> Backup</button>
          <button class="btn btn-primary btn-sm" @click="openNewTask"><i class="bi bi-plus-lg me-1"></i> Nova tarefa</button>
        </div>
      </header>

      <div class="content-wrap">
        <template v-if="activeView === 'dashboard'">
          <section class="page-heading">
            <div><div class="eyebrow">{{ todayLabel }}</div><h1>Visão geral</h1><p>Organize o trabalho. Preserve o foco. Faça a IVA avançar.</p></div>
          </section>

          <section class="stats-grid">
            <article class="stat-card"><div class="stat-top"><span>Tarefas pendentes</span><i class="bi bi-list-task"></i></div><strong>{{ pendingTasks.length }}</strong><small>Em toda a operação</small></article>
            <article class="stat-card"><div class="stat-top"><span>Tarefas concluídas</span><i class="bi bi-check-circle"></i></div><strong>{{ completedTasks.length }}</strong><small>Bom trabalho, continue assim</small></article>
            <article class="stat-card"><div class="stat-top"><span>Projetos ativos</span><i class="bi bi-kanban"></i></div><strong>{{ data.projects.filter(p => p.status === 'ativo').length }}</strong><small>Frentes em andamento</small></article>
            <article class="stat-card"><div class="stat-top"><span>Prioridades críticas</span><i class="bi bi-flag"></i></div><strong>{{ pendingTasks.filter(t => t.priority === 'P0').length }}</strong><small>Precisam de atenção primeiro</small></article>
          </section>

          <section class="dashboard-grid">
            <div class="panel task-panel">
              <div class="panel-heading"><div><h2>Próximas tarefas</h2><p>Prioridades mais importantes primeiro</p></div><button class="text-action" @click="activeView = 'tasks'">Ver todas <i class="bi bi-arrow-right"></i></button></div>
              <div v-if="pendingTasks.length" class="task-list compact-list">
                <div v-for="task in [...pendingTasks].sort((a,b) => priorityRank(a.priority)-priorityRank(b.priority)).slice(0,6)" :key="task.id" class="task-row">
                  <button class="check-button" aria-label="Concluir tarefa" @click="toggleTask(task)"><i class="bi bi-circle"></i></button>
                  <div class="task-main"><strong>{{ task.title }}</strong><small>{{ projectName(task.projectId) }}</small></div>
                  <span class="priority-pill" :class="priorityClass(task.priority)">{{ task.priority }}</span>
                </div>
              </div>
              <div v-else class="empty-state"><i class="bi bi-check2-circle"></i><strong>Tudo em dia!</strong><span>Nenhuma tarefa pendente.</span></div>
            </div>
            <div class="panel tray-panel">
              <div class="panel-heading"><div><h2>Preparação Tray</h2><p>Reunião de parceria · 05/01/2027</p></div><span class="priority-pill priority-p0">P0</span></div>
              <div class="progress-meta"><strong>{{ trayProgress }}%</strong><span>{{ trayDone }} de {{ trayTasks.length }} tarefas</span></div>
              <div class="progress custom-progress"><div class="progress-bar" :style="{ width: `${trayProgress}%` }"></div></div>
              <p class="tray-note">A prioridade é chegar à reunião com a apresentação, os serviços, os preços e o portfólio organizados.</p>
              <button class="btn btn-outline-primary btn-sm w-100" @click="projectFilter = 'tray'; activeView = 'tasks'">Acompanhar preparação <i class="bi bi-arrow-right ms-1"></i></button>
            </div>
          </section>

          <section class="panel weekly-panel">
            <div class="panel-heading"><div><h2>Foco da semana</h2><p>Até três entregas importantes, sem transformar o plano em uma cobrança.</p></div><button class="text-action" @click="activeView = 'week'">Gerenciar <i class="bi bi-arrow-right"></i></button></div>
            <div class="weekly-inline">
              <div v-for="item in data.weeklyFocus" :key="item.id" class="weekly-item"><button class="check-button" :class="{ checked: item.done }" @click="item.done = !item.done"><i :class="item.done ? 'bi bi-check-circle-fill' : 'bi bi-circle'"></i></button><span :class="{ done: item.done }">{{ item.title }}</span></div>
            </div>
          </section>
        </template>

        <template v-else-if="activeView === 'tasks'">
          <section class="page-heading"><div><div class="eyebrow">EXECUÇÃO</div><h1>Tarefas</h1><p>Um passo de cada vez. Priorize antes de adicionar mais trabalho.</p></div><button class="btn btn-primary" @click="openNewTask"><i class="bi bi-plus-lg me-1"></i> Nova tarefa</button></section>
          <section class="panel">
            <div class="filters-row"><div class="search-box"><i class="bi bi-search"></i><input v-model="search" placeholder="Buscar tarefa..."></div><CustomSelect v-model="projectFilter" :options="projectFilterOptions" aria-label="Filtrar por projeto" /><CustomSelect v-model="statusFilter" :options="statusFilterOptions" aria-label="Filtrar por status" /></div>
            <div class="task-list full-list">
              <div v-for="task in filteredTasks" :key="task.id" class="task-row">
                <button class="check-button" :class="{ checked: task.status === 'concluida' }" @click="toggleTask(task)"><i :class="task.status === 'concluida' ? 'bi bi-check-circle-fill' : 'bi bi-circle'"></i></button>
                <div class="task-main"><strong :class="{ 'task-done': task.status === 'concluida' }">{{ task.title }}</strong><small>{{ projectName(task.projectId) }} <span v-if="task.dueDate">· {{ new Date(`${task.dueDate}T12:00:00`).toLocaleDateString('pt-BR') }}</span></small><p v-if="task.notes">{{ task.notes }}</p></div>
                <span class="priority-pill" :class="priorityClass(task.priority)">{{ task.priority }}</span>
                <div class="task-actions"><button aria-label="Editar tarefa" @click="editTask(task)"><i class="bi bi-pencil"></i></button><button aria-label="Excluir tarefa" @click="deleteTask(task)"><i class="bi bi-trash3"></i></button></div>
              </div>
              <div v-if="!filteredTasks.length" class="empty-state"><i class="bi bi-inbox"></i><strong>Nenhuma tarefa encontrada</strong><span>Tente alterar os filtros ou cadastre uma nova tarefa.</span></div>
            </div>
          </section>
        </template>

        <template v-else-if="activeView === 'projects'">
          <section class="page-heading"><div><div class="eyebrow">PORTFÓLIO DE TRABALHO</div><h1>Projetos</h1><p>Visualize todas as frentes da IVA sem perder de vista a capacidade disponível.</p></div></section>
          <section class="projects-grid">
            <article v-for="project in data.projects" :key="project.id" class="panel project-card">
              <div class="project-card-top"><span class="project-category">{{ project.category }}</span><span class="project-status" :class="`status-${project.status}`">{{ project.status === 'ativo' ? 'Em andamento' : project.status === 'pausado' ? 'Pausado' : 'Planejado' }}</span></div>
              <h2>{{ project.name }}</h2><p>{{ project.description }}</p>
              <div class="project-meta"><span>{{ data.tasks.filter(t => t.projectId === project.id && t.status !== 'concluida').length }} tarefas pendentes</span><span>{{ data.tasks.filter(t => t.projectId === project.id && t.status === 'concluida').length }} concluídas</span></div>
              <button class="text-action" @click="projectFilter = project.id; activeView = 'tasks'">Ver tarefas <i class="bi bi-arrow-right"></i></button>
            </article>
          </section>
        </template>

        <template v-else>
          <section class="page-heading"><div><div class="eyebrow">PLANEJAMENTO FLEXÍVEL</div><h1>Foco da semana</h1><p>Planeje de forma realista. A referência é avançar, não preencher cada hora.</p></div><button class="btn btn-primary" @click="addWeeklyItem"><i class="bi bi-plus-lg me-1"></i> Adicionar foco</button></section>
          <section class="week-layout">
            <div class="panel"><div class="panel-heading"><div><h2>Entregas prioritárias</h2><p>Marque cada item conforme avançar.</p></div><span class="week-count">{{ data.weeklyFocus.filter(i => i.done).length }}/{{ data.weeklyFocus.length }}</span></div>
              <div class="weekly-list"><div v-for="item in data.weeklyFocus" :key="item.id" class="weekly-row"><button class="check-button" :class="{ checked: item.done }" @click="item.done = !item.done"><i :class="item.done ? 'bi bi-check-circle-fill' : 'bi bi-circle'"></i></button><span :class="{ done: item.done }">{{ item.title }}</span><button class="remove-button" aria-label="Remover foco" @click="removeWeeklyItem(item)"><i class="bi bi-x-lg"></i></button></div><div v-if="!data.weeklyFocus.length" class="empty-state"><i class="bi bi-calendar-plus"></i><strong>Semana sem focos definidos</strong><span>Adicione uma entrega importante para começar.</span></div></div>
            </div>
            <div class="panel capacity-card"><div class="panel-heading"><div><h2>Capacidade disponível</h2><p>Referência operacional</p></div><i class="bi bi-clock-history capacity-icon"></i></div><div class="capacity-number">10–12 <small>horas / semana</small></div><p>Planejamento inicial baseado em uma média aproximada de 2 horas por dia, com flexibilidade para dias mais cheios ou descanso.</p><div class="capacity-rule"><i class="bi bi-info-circle"></i><span>Evite assumir prazos antes de estimar o esforço e combinar a entrega com cada envolvido.</span></div></div>
          </section>
        </template>

        <footer class="app-footer"><span>IVA | Inovação que Vira Ação</span><span>Última atualização local: {{ lastUpdated }}</span></footer>
      </div>
    </main>

    <div v-if="showTaskForm" class="modal-backdrop-custom" @click.self="showTaskForm = false">
      <form class="task-modal" @submit.prevent="saveTask">
        <div class="modal-heading"><div><div class="eyebrow">GESTÃO DE TAREFAS</div><h2>{{ editingTaskId ? 'Editar tarefa' : 'Nova tarefa' }}</h2></div><button type="button" class="close-button" @click="showTaskForm = false"><i class="bi bi-x-lg"></i></button></div>
        <label class="form-label">Nome da tarefa *</label><input v-model="taskForm.title" class="form-control" required maxlength="140" placeholder="Ex.: Revisar apresentação comercial">
        <div class="form-two-col"><div><label class="form-label">Projeto</label><CustomSelect v-model="taskForm.projectId" :options="projectOptions" aria-label="Projeto" /></div><div><label class="form-label">Prioridade</label><CustomSelect v-model="taskForm.priority" :options="priorityOptions" aria-label="Prioridade" /></div></div>
        <div class="form-two-col"><div><label class="form-label">Status</label><CustomSelect v-model="taskForm.status" :options="statusOptions" aria-label="Status" /></div><div><label class="form-label">Data (opcional)</label><input v-model="taskForm.dueDate" type="date" class="form-control"></div></div>
        <label class="form-label">Observações</label><textarea v-model="taskForm.notes" class="form-control" rows="3" placeholder="Detalhes, contexto ou próximos passos..."></textarea>
        <div class="modal-actions"><button type="button" class="btn btn-outline-secondary" @click="showTaskForm = false">Cancelar</button><button type="submit" class="btn btn-primary">{{ editingTaskId ? 'Salvar alterações' : 'Adicionar tarefa' }}</button></div>
      </form>
    </div>

    <input ref="fileInput" type="file" accept="application/json,.json" hidden @change="importBackup">
    <div v-if="toast" class="toast-message"><i class="bi bi-check-circle-fill"></i>{{ toast }}</div>
    <div class="backup-tools"><button title="Importar backup" @click="fileInput?.click()"><i class="bi bi-upload"></i></button><button title="Restaurar dados iniciais" @click="resetData"><i class="bi bi-arrow-counterclockwise"></i></button></div>
  </div>
</template>
