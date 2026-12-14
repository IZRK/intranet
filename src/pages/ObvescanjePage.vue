<template>
  <q-page class="page-wrap">
    <section class="content-header">
      <div class="content-header-row">
        <div>
          <h1 class="page-title">{{ $t('messaging.title') }}</h1>
          <p class="page-lead">{{ $t('messaging.lead') }}</p>
        </div>
        <q-btn
          v-if="auth.isAuthenticated"
          unelevated
          color="primary"
          :label="
            showGroupsPanel ? $t('messaging.hideGroupsPanel') : $t('messaging.showGroupsPanel')
          "
          @click="toggleGroupsPanel"
        />
      </div>
    </section>
    <div class="page-grid" :class="{ 'page-grid-single': !showGroupsPanel }">
      <q-card v-if="showGroupsPanel" flat bordered class="panel-card">
        <q-card-section class="row items-center justify-between">
          <div>
            <div class="panel-title">{{ $t('messaging.listsTitle') }}</div>
            <div class="panel-subtitle">{{ $t('messaging.manageLists') }}</div>
          </div>
          <q-btn
            v-if="auth.isAuthenticated"
            flat
            dense
            round
            color="primary"
            icon="add"
            class="group-add-button"
            :aria-label="$t('messaging.openGroupEditor')"
            @click="toggleGroupEditor"
          >
            <q-tooltip>{{ $t('messaging.openGroupEditor') }}</q-tooltip>
          </q-btn>
        </q-card-section>

        <q-card-section v-if="!auth.isAuthenticated" class="q-gutter-md">
          <q-banner rounded class="banner-info">
            {{ $t('messaging.loginRequired') }}
          </q-banner>
          <q-btn unelevated color="primary" :label="$t('messaging.goToLogin')" to="/login" />
        </q-card-section>

        <template v-else>
          <q-card-section v-if="messaging.error" class="q-pb-none">
            <q-banner rounded class="status-banner status-banner-danger">
              {{ $t('messaging.loadError') }}
            </q-banner>
          </q-card-section>

          <q-card-section>
            <q-list bordered separator class="rounded-borders">
              <q-item v-for="group in messaging.groups" :key="group.id">
                <q-item-section>
                  <q-item-label>{{ group.name }}</q-item-label>
                  <q-item-label caption>
                    {{ group.description || $t('messaging.noDescription') }} ·
                    {{ group.member_count }} {{ $t('messaging.recipients') }}
                  </q-item-label>
                  <q-item-label caption class="group-recipient-line">
                    {{ groupRecipients(group) || $t('messaging.noRecipientsListed') }}
                  </q-item-label>
                </q-item-section>
                <q-item-section side top>
                  <div class="group-item-actions">
                    <q-btn
                      flat
                      dense
                      round
                      icon="edit"
                      :aria-label="$t('messaging.editList')"
                      @click="editGroup(group)"
                    >
                      <q-tooltip>{{ $t('messaging.editList') }}</q-tooltip>
                    </q-btn>
                    <q-btn
                      flat
                      dense
                      round
                      icon="delete"
                      color="negative"
                      :aria-label="$t('messaging.deleteList')"
                      @click="confirmDeleteGroup(group)"
                    >
                      <q-tooltip>{{ $t('messaging.deleteList') }}</q-tooltip>
                    </q-btn>
                  </div>
                </q-item-section>
              </q-item>
            </q-list>
          </q-card-section>
          <transition name="auth-fade">
            <q-card-section v-if="showGroupEditor" class="q-gutter-md group-editor">
              <div class="panel-title small">{{ $t('messaging.newList') }}</div>
              <q-input v-model="newGroup.name" outlined :label="$t('messaging.listName')" />
              <q-input
                v-model="newGroup.description"
                outlined
                type="textarea"
                :label="$t('messaging.description')"
              />
              <q-select
                v-model="newGroup.userIds"
                outlined
                multiple
                emit-value
                map-options
                option-value="id"
                option-label="name"
                :options="messaging.users"
                :label="$t('messaging.internalUsers')"
              />
              <q-input
                v-model="newGroup.externalEmail"
                outlined
                :label="$t('messaging.externalEmail')"
                :hint="$t('messaging.optional')"
              />
              <q-input
                v-model="newGroup.externalPhone"
                outlined
                :label="$t('messaging.externalPhone')"
                :hint="$t('messaging.optional')"
              />
              <div class="group-editor-actions">
                <q-btn
                  unelevated
                  color="primary"
                  :label="editingGroupId ? $t('messaging.updateList') : $t('messaging.saveList')"
                  @click="saveGroup"
                />
                <q-btn
                  flat
                  no-caps
                  color="primary"
                  :label="$t('messaging.cancel')"
                  @click="closeGroupEditor"
                />
              </div>
            </q-card-section>
          </transition>
        </template>
      </q-card>

      <q-card flat bordered class="panel-card" id="message-composer">
        <q-card-section>
          <div class="panel-title">{{ $t('messaging.newMessage') }}</div>
          <div class="panel-subtitle">{{ $t('messaging.newMessageText') }}</div>
        </q-card-section>
        <q-card-section class="q-gutter-md">
          <div class="method-tabs-wrap">
            <q-tabs
              v-model="form.method"
              align="left"
              dense
              no-caps
              inline-label
              class="method-tabs"
              active-color="primary"
              indicator-color="primary"
            >
              <q-tab
                v-for="option in methodOptions"
                :key="option.value"
                :name="option.value"
                :label="option.label"
                class="method-tab"
              />
            </q-tabs>
            <div class="method-panel">
              <q-toggle
                v-if="form.method === 'sms' && auth.isAuthenticated && auth.isAdmin"
                v-model="form.directSms"
                :label="$t('messaging.directSms')"
              />
              <q-input
                v-if="isDirectSms"
                v-model="form.phoneNumber"
                type="textarea"
                autogrow
                outlined
                :label="$t('messaging.smsPhoneNumber')"
                :hint="$t('messaging.smsPhoneHint')"
              />
              <q-select
                v-else
                v-model="form.groupId"
                outlined
                emit-value
                map-options
                :label="$t('messaging.group')"
                option-value="id"
                option-label="name"
                :options="messaging.groups"
              />
              <q-input
                v-if="!isDirectSms"
                :model-value="selectedRecipientsText"
                dense
                outlined
                readonly
                :label="$t('messaging.recipientsPreview')"
                :hint="$t('messaging.recipientsPreviewHint')"
                class="copy-field recipients-preview-field"
                @click="copyRecipients"
              />
              <q-select
                v-if="!isDirectSms"
                v-model="form.cc"
                outlined
                multiple
                use-input
                use-chips
                input-debounce="0"
                option-value="value"
                option-label="label"
                :options="filteredCcOptions"
                :label="$t('messaging.cc')"
                :hint="ccHint"
                @filter="filterCcOptions"
                @new-value="addCcOption"
              >
                <template #option="scope">
                  <q-item v-bind="scope.itemProps">
                    <q-item-section>
                      <q-item-label>{{ scope.opt.label }}</q-item-label>
                      <q-item-label v-if="ccOptionMeta(scope.opt)" caption>
                        {{ ccOptionMeta(scope.opt) }}
                      </q-item-label>
                    </q-item-section>
                  </q-item>
                </template>
              </q-select>
              <q-input
                v-if="form.method === 'email'"
                v-model="form.subject"
                outlined
                :label="$t('messaging.subject')"
              />
              <q-file
                v-if="form.method === 'email'"
                v-model="attachments"
                class="message-attachments"
                outlined
                multiple
                append
                use-chips
                clearable
                :max-files="10"
                :max-total-size="10 * 1024 * 1024"
                :label="$t('messaging.attachments')"
                :hint="$t('messaging.attachmentsHint')"
                @rejected="attachmentsRejected"
              >
                <template #prepend><q-icon name="attach_file" /></template>
              </q-file>
              <q-editor
                v-if="form.method === 'email'"
                v-model="form.message"
                min-height="12rem"
                :toolbar="editorToolbar"
              />
              <q-input
                v-else
                v-model="form.message"
                outlined
                autogrow
                type="textarea"
                :label="$t('messaging.smsMessage')"
                maxlength="160"
                counter
              />
            </div>
          </div>
          <q-btn
            unelevated
            color="primary"
            :label="$t('messaging.saveMessage')"
            :disable="!canSend"
            :loading="sending"
            @click="sendMessage"
          />
          <div aria-live="polite" aria-atomic="true">
            <q-banner
              v-if="failedSmsRecipients.length"
              rounded
              class="status-banner status-banner-danger"
            >
              {{
                $t('messaging.partialDirectSmsDelivery', {
                  accepted: delivery.delivered_count,
                  total: delivery.recipient_count,
                  phones: failedSmsRecipients.join(', '),
                })
              }}
            </q-banner>
            <q-banner
              v-else-if="partialEmailDelivery"
              rounded
              class="status-banner status-banner-danger"
            >
              {{
                $t('messaging.partialEmailDelivery', {
                  delivered: delivery.delivered_count,
                  total: delivery.recipient_count,
                })
              }}
            </q-banner>
            <q-banner v-else-if="delivery" rounded class="status-banner status-banner-success">
              {{
                delivery.method === 'sms' && delivery.group === null
                  ? $t('messaging.directSmsSent', { phones: delivery.recipients.join(', ') })
                  : $t('messaging.deliveryInfo', {
                      count: delivery.recipient_count,
                      group: delivery.group,
                      method: delivery.method,
                    })
              }}
            </q-banner>
          </div>
        </q-card-section>
      </q-card>
    </div>

    <q-card flat bordered class="panel-card history-card">
      <q-card-section class="row items-center justify-between">
        <div>
          <div class="panel-title">{{ $t('messaging.historyTitle') }}</div>
          <div class="panel-subtitle">{{ $t('messaging.historySubtitle') }}</div>
        </div>
        <q-btn
          v-if="messaging.historyHasMore"
          flat
          no-caps
          color="primary"
          :label="$t('messaging.showMoreHistory')"
          :loading="messaging.historyLoading"
          :disable="deletingHistoryId !== null"
          @click="loadMoreHistory"
        />
      </q-card-section>
      <q-card-section v-if="!visibleHistory.length && !messaging.historyLoading">
        <q-banner rounded class="banner-info">
          {{ $t('messaging.noHistory') }}
        </q-banner>
      </q-card-section>
      <q-list v-else separator class="history-list">
        <q-expansion-item
          v-for="item in visibleHistory"
          :key="item.id"
          class="history-item"
          expand-separator
          switch-toggle-side
          header-class="history-item-header"
        >
          <template #header>
            <q-item-section>
              <q-item-label class="history-snippet">{{
                messageSnippet(item)
              }}</q-item-label>
              <q-item-label caption>
                {{ historyMeta(item) }}
              </q-item-label>
            </q-item-section>
            <q-item-section side top>
              <div class="history-item-actions">
                <q-btn
                  flat
                  round
                  dense
                  icon="history"
                  color="primary"
                  :aria-label="$t('messaging.prefillFromHistory')"
                  :title="$t('messaging.prefillFromHistory')"
                  @click.stop="prefillFromHistory(item)"
                />
                <q-btn
                  v-if="auth.isAuthenticated && auth.isAdmin"
                  flat
                  round
                  dense
                  icon="delete"
                  color="negative"
                  :aria-label="$t('messaging.deleteHistoryEntry')"
                  :title="$t('messaging.deleteHistoryEntry')"
                  :loading="deletingHistoryId === item.id"
                  :disable="!canDeleteHistory"
                  @click.stop="confirmDeleteHistoryEntry(item)"
                />
              </div>
            </q-item-section>
          </template>
          <q-card flat class="history-body">
            <q-card-section>
              <div v-if="item.subject" class="history-subject">{{ item.subject }}</div>
              <dl v-if="item.method === 'email' && item.email_recipients" class="history-recipients">
                <dt>{{ $t('messaging.recipientsPreview') }}</dt>
                <dd>{{ item.email_recipients.to.join(', ') || '—' }}</dd>
                <template v-if="item.email_recipients.cc.length">
                  <dt>{{ $t('messaging.cc') }}</dt>
                  <dd>{{ item.email_recipients.cc.join(', ') }}</dd>
                </template>
              </dl>
              <p v-else-if="item.method === 'email'" class="q-mb-sm">
                {{ $t('messaging.historyRecipientsUnavailable') }}
              </p>
              <div v-if="item.method === 'sms'" class="history-message history-sms">
                {{ item.message }}
              </div>
              <div v-else class="history-message" v-html="normalizedHistoryHtml(item.message)"></div>
            </q-card-section>
          </q-card>
        </q-expansion-item>
      </q-list>
    </q-card>
    <q-dialog
      :model-value="Boolean(deleteConfirmation)"
      aria-labelledby="messaging-delete-title"
      @update:model-value="!$event && (deleteConfirmation = null)"
    >
      <q-card>
        <q-card-section id="messaging-delete-title" class="panel-title">
          {{ deleteConfirmation?.title }}
        </q-card-section>
        <q-card-section>
          {{ deleteConfirmation?.message }}
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat no-caps :label="$t('messaging.cancel')" autofocus v-close-popup />
          <q-btn
            unelevated
            no-caps
            color="negative"
            :label="$t('messaging.delete')"
            @click="confirmDeletion"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script>
import { defineComponent } from 'vue'
import { Notify } from 'quasar'
import { useAuthStore } from 'stores/auth-store'
import { useMessagingStore } from 'stores/messaging-store'
import { i18n } from 'boot/i18n'
import { AUTO_REFRESH_INTERVAL_MS, buildSnapshot } from 'src/utils/auto-refresh'

function normalizeHistoryHtml(html) {
  return String(html || '').replace(/&(nbsp|#160|#xA0);/gi, ' ')
}

function directSmsHistoryNumbers(item) {
  return item.direct_phone_numbers || (item.direct_phone_number ? [item.direct_phone_number] : [])
}

function normalizeCcUser(user) {
  const id = Number(user.id)
  const name = String(user.name || '').trim()
  const email = String(user.email || '').trim()
  const mobileNumber = String(user.mobile_number || '').trim()
  const phoneNumber = String(mobileNumber || user.phone_number || '').trim()
  const label = name || email || `#${id}`

  return {
    type: 'user',
    value: `user:${id}`,
    user_id: id,
    label,
    email,
    mobile_number: mobileNumber,
    phone_number: phoneNumber,
    search_text: `${label} ${email} ${mobileNumber} ${phoneNumber}`.trim().toLowerCase(),
  }
}

function normalizeCcEmail(email) {
  const value = String(email || '').trim().toLowerCase()

  return {
    type: 'email',
    value: `email:${value}`,
    label: value,
    email: value,
    phone_number: '',
    search_text: value,
  }
}

function isValidEmail(email) {
  return /^[\w\d_\-+.]+@[\w\d-]+(\.[\w\d-]+)*\.\w\w+$/i.test(String(email || '').trim())
}

export default defineComponent({
  name: 'ObvescanjePage',
  data() {
    return {
      auth: useAuthStore(),
      messaging: useMessagingStore(),
      delivery: null,
      sending: false,
      deleteConfirmation: null,
      deletingHistoryId: null,
      attachments: [],
      showGroupsPanel: false,
      showGroupEditor: false,
      editingGroupId: null,
      ccDirectory: [],
      ccDirectoryMap: {},
      ccOptions: [],
      filteredCcOptions: [],
      editorToolbar: [['bold', 'italic', 'underline'], ['unordered', 'ordered'], ['link']],
      form: {
        method: 'email',
        groupId: null,
        directSms: false,
        phoneNumber: '',
        subject: '',
        message: '',
        cc: [],
      },
      newGroup: {
        name: '',
        description: '',
        userIds: [],
        externalEmail: '',
        externalPhone: '',
      },
      autoRefreshTimer: null,
      autoRefreshPending: false,
    }
  },
  computed: {
    isDirectSms() {
      return this.form.method === 'sms' && this.auth.isAdmin && this.form.directSms
    },
    canSend() {
      return this.auth.isAuthenticated &&
        this.deletingHistoryId === null &&
        (!this.isDirectSms || Boolean(this.form.phoneNumber.trim() && this.form.message.trim()))
    },
    canDeleteHistory() {
      return this.auth.isAuthenticated && this.auth.isAdmin &&
        this.deletingHistoryId === null && !this.sending &&
        !this.messaging.historyLoading
    },
    visibleHistory() {
      return this.auth.isAdmin
        ? this.messaging.history
        : this.messaging.history.filter((item) => !directSmsHistoryNumbers(item).length)
    },
    methodOptions() {
      return [
        { label: i18n.global.t('messaging.email'), value: 'email' },
        { label: i18n.global.t('messaging.sms'), value: 'sms' },
      ]
    },
    selectedGroup() {
      return this.messaging.groups.find((group) => group.id === this.form.groupId) || null
    },
    selectedRecipientsText() {
      if (!this.selectedGroup) {
        return ''
      }

      const recipients = (this.selectedGroup.members || [])
        .map((member) => {
          if (this.form.method === 'sms') {
            return member.phone_number || null
          }

          return member.email || null
        })
        .filter(Boolean)

      return recipients.join(', ')
    },
    partialEmailDelivery() {
      return (
        this.delivery?.method === 'email' &&
        this.delivery.delivered_count < this.delivery.recipient_count
      )
    },
    failedSmsRecipients() {
      return this.delivery?.failed_recipients || []
    },
    ccHint() {
      return this.form.method === 'sms'
        ? this.$t('messaging.ccSmsHint')
        : this.$t('messaging.ccHint')
    },
  },
  async mounted() {
    if (this.auth.token) {
      await this.auth.bootstrap()
    }
    if (this.auth.isAuthenticated) {
      await Promise.all([this.messaging.load(), this.messaging.loadHistory()])
      this.rebuildCcDirectory()
      this.startAutoRefresh()
    }
  },
  beforeUnmount() {
    this.stopAutoRefresh()
  },
  methods: {
    startAutoRefresh() {
      this.stopAutoRefresh()
      this.autoRefreshTimer = window.setInterval(() => {
        this.runAutoRefresh()
      }, AUTO_REFRESH_INTERVAL_MS)
    },
    stopAutoRefresh() {
      if (this.autoRefreshTimer) {
        window.clearInterval(this.autoRefreshTimer)
        this.autoRefreshTimer = null
      }
    },
    shouldAutoRefresh() {
      return (
        this.auth.isAuthenticated &&
        !this.showGroupEditor &&
        !this.sending &&
        this.deletingHistoryId === null &&
        !this.autoRefreshPending &&
        !this.messaging.loading &&
        !this.messaging.historyLoading
      )
    },
    createAutoRefreshSnapshot() {
      return buildSnapshot({
        groups: this.messaging.groups,
        users: this.messaging.users,
        history: this.messaging.history,
        historyHasMore: this.messaging.historyHasMore,
        historyTotal: this.messaging.historyTotal,
      })
    },
    async refreshPageState() {
      await Promise.all([
        this.messaging.load(),
        this.messaging.loadHistory({
          limit: Math.max(this.messaging.history.length, 10),
        }),
      ])
      this.rebuildCcDirectory()
    },
    async runAutoRefresh() {
      if (!this.shouldAutoRefresh()) {
        return
      }

      const previousSnapshot = this.createAutoRefreshSnapshot()
      this.autoRefreshPending = true

      try {
        await this.refreshPageState()
        if (previousSnapshot !== this.createAutoRefreshSnapshot()) {
          Notify.create({
            type: 'info',
            message: this.$t('app.autoRefreshNotice'),
          })
        }
      } finally {
        this.autoRefreshPending = false
      }
    },
    toggleGroupsPanel() {
      this.showGroupsPanel = !this.showGroupsPanel
      if (!this.showGroupsPanel) {
        this.closeGroupEditor()
      }
    },
    toggleGroupEditor() {
      if (this.showGroupEditor) {
        this.closeGroupEditor()
        return
      }

      this.editingGroupId = null
      this.resetNewGroup()
      this.showGroupEditor = true
    },
    closeGroupEditor() {
      this.showGroupEditor = false
      this.editingGroupId = null
    },
    rebuildCcDirectory() {
      const directory = (this.messaging.users || []).map(normalizeCcUser)
      this.ccDirectory = directory
      this.ccDirectoryMap = directory.reduce((acc, option) => {
        acc[option.value] = option
        return acc
      }, {})

      const selectedCustomOptions = (this.form.cc || [])
        .map((item) => item?.value || null)
        .map((value) => this.ccOptions.find((option) => option.value === value))
        .filter((option) => option?.type === 'email')

      this.ccOptions = [...directory, ...selectedCustomOptions]
      this.resetCcOptions()
    },
    resetCcOptions() {
      this.filteredCcOptions = [...this.ccOptions]
    },
    filterCcOptions(value, update) {
      update(() => {
        const needle = String(value || '').trim().toLowerCase()
        const options = !needle
          ? this.ccOptions
          : this.ccOptions.filter((option) => option.search_text.includes(needle))

        this.filteredCcOptions = options
      })
    },
    addCcOption(value, done) {
      const normalizedValue = String(value || '').trim().toLowerCase()
      if (!normalizedValue) {
        done()
        return
      }

      if (!isValidEmail(normalizedValue)) {
        Notify.create({
          type: 'negative',
          message: i18n.global.t('messaging.invalidCcEmail'),
        })
        done()
        return
      }

      const option = normalizeCcEmail(normalizedValue)
      if (!this.ccOptions.some((existing) => existing.value === option.value)) {
        this.ccOptions = [...this.ccOptions, option]
      }
      done(option, 'add-unique')
    },
    resetNewGroup() {
      this.newGroup.name = ''
      this.newGroup.description = ''
      this.newGroup.userIds = []
      this.newGroup.externalEmail = ''
      this.newGroup.externalPhone = ''
    },
    editGroup(group) {
      this.showGroupsPanel = true
      this.showGroupEditor = true
      this.editingGroupId = group.id
      this.newGroup.name = group.name || ''
      this.newGroup.description = group.description || ''
      this.newGroup.userIds = (group.members || [])
        .filter((member) => member.user_id)
        .map((member) => member.user_id)

      const externalMember = (group.members || []).find((member) => !member.user_id)
      this.newGroup.externalEmail = externalMember?.email || ''
      this.newGroup.externalPhone = externalMember?.phone_number || ''
    },
    async saveGroup() {
      const isEditing = Boolean(this.editingGroupId)
      try {
        const members = this.newGroup.userIds.map((userId) => ({ user_id: userId }))
        if (this.newGroup.externalEmail || this.newGroup.externalPhone) {
          members.push({
            external_name: i18n.global.t('messaging.externalContact'),
            email: this.newGroup.externalEmail || null,
            phone_number: this.newGroup.externalPhone || null,
          })
        }

        const payload = {
          name: this.newGroup.name,
          description: this.newGroup.description,
          members,
        }

        if (this.editingGroupId) {
          await this.messaging.updateGroup({
            id: this.editingGroupId,
            ...payload,
          })
        } else {
          await this.messaging.createGroup(payload)
        }

        this.rebuildCcDirectory()

        this.resetNewGroup()
        this.closeGroupEditor()
        Notify.create({
          type: 'positive',
          message: i18n.global.t(
            isEditing ? 'messaging.updateListSuccess' : 'messaging.createListSuccess',
          ),
        })
      } catch {
        Notify.create({
          type: 'negative',
          message: i18n.global.t(
            isEditing ? 'messaging.updateListFailed' : 'messaging.createListFailed',
          ),
        })
      }
    },
    confirmDeleteGroup(group) {
      this.deleteConfirmation = {
        title: this.$t('messaging.deleteList'),
        message: this.$t('messaging.deleteListConfirm', { name: group.name }),
        action: () => this.deleteGroup(group),
      }
    },
    confirmDeletion() {
      const confirmation = this.deleteConfirmation
      this.deleteConfirmation = null
      return confirmation?.action()
    },

    async deleteGroup(group) {
      try {
        await this.messaging.deleteGroup(group.id)
        if (this.editingGroupId === group.id) {
          this.closeGroupEditor()
          this.resetNewGroup()
        }
        Notify.create({ type: 'positive', message: i18n.global.t('messaging.deleteListSuccess') })
      } catch {
        Notify.create({ type: 'negative', message: i18n.global.t('messaging.deleteListFailed') })
      }
    },
    async copyRecipients() {
      if (!this.selectedRecipientsText) {
        return
      }

      try {
        await navigator.clipboard.writeText(this.selectedRecipientsText)
        Notify.create({ type: 'positive', message: i18n.global.t('messaging.recipientsCopied') })
      } catch {
        Notify.create({
          type: 'negative',
          message: i18n.global.t('messaging.recipientsCopyFailed'),
        })
      }
    },
    historyMeta(item) {
      return [
        item.sender_name || this.$t('messaging.unknownSender'),
        directSmsHistoryNumbers(item).join(', ') || item.group_name || this.$t('messaging.unknownGroup'),
        this.formatDate(item.created_at),
      ].join(' · ')
    },
    formatDate(value) {
      if (!value) {
        return ''
      }

      return new Intl.DateTimeFormat(this.$i18n.locale, {
        dateStyle: 'medium',
        timeStyle: 'short',
      }).format(new Date(value.replace(' ', 'T')))
    },
    messageSnippet(item) {
      const text = item.method === 'sms'
        ? (item.message || '')
        : normalizeHistoryHtml(item.message).replace(/<[^>]+>/g, ' ')
      const plain = text.replace(/\s+/g, ' ').trim()

      if (plain.length <= 120) {
        return plain || this.$t('messaging.emptyHistoryBody')
      }

      return `${plain.slice(0, 120)}...`
    },
    normalizedHistoryHtml(html) {
      return normalizeHistoryHtml(html)
    },
    ccOptionMeta(option) {
      if (option?.type === 'email') {
        return option?.email || ''
      }

      return this.form.method === 'sms'
        ? option?.mobile_number || option?.phone_number || ''
        : option?.email || ''
    },
    async loadMoreHistory() {
      await this.messaging.loadHistory({
        offset: this.messaging.history.length,
        limit: 10,
        append: true,
      })
    },
    confirmDeleteHistoryEntry(item) {
      this.deleteConfirmation = {
        title: this.$t('messaging.deleteHistoryEntry'),
        message: this.$t('messaging.deleteHistoryConfirm'),
        action: () => this.deleteHistoryEntry(item),
      }
    },
    async deleteHistoryEntry(item) {
      if (!this.canDeleteHistory) {
        return
      }

      this.deletingHistoryId = item.id
      try {
        await this.messaging.deleteHistoryEntry(item.id)
        Notify.create({ type: 'positive', message: this.$t('messaging.deleteHistorySuccess') })
      } catch {
        Notify.create({ type: 'negative', message: this.$t('messaging.deleteHistoryFailed') })
      } finally {
        this.deletingHistoryId = null
      }
    },
    prefillFromHistory(item) {
      this.delivery = null
      const numbers = directSmsHistoryNumbers(item)
      this.form.method = item.method || 'email'
      this.form.groupId = this.messaging.groups.find((group) => group.id === item.group_id)?.id ?? null
      this.form.directSms = numbers.length > 0
      this.form.phoneNumber = numbers.join(', ')
      this.form.subject = item.subject || ''
      this.form.message = item.message || ''
      this.form.cc = []
      this.attachments = []

      document.getElementById('message-composer')?.scrollIntoView({
        behavior: 'smooth',
        block: 'start',
      })

      Notify.create({
        type: 'positive',
        message: i18n.global.t('messaging.prefillFromHistorySuccess'),
      })
    },
    groupRecipients(group) {
      const recipients = (group.members || [])
        .map(
          (member) =>
            member.display_name ||
            member.external_name ||
            member.email ||
            member.phone_number ||
            null,
        )
        .filter(Boolean)

      return recipients.join(', ')
    },
    attachmentsRejected() {
      Notify.create({ type: 'negative', message: i18n.global.t('messaging.attachmentsHint') })
    },
    async sendMessage() {
      if (this.sending || !this.canSend) {
        return
      }

      this.sending = true
      this.delivery = null
      const { method, message } = this.form
      const directSms = this.isDirectSms
      try {
        const payload = directSms ? {
          method,
          message,
          phone_number: this.form.phoneNumber,
        } : {
          attachments: method === 'email' ? this.attachments || [] : [],
          method,
          group_id: this.form.groupId,
          subject: this.form.subject,
          message,
          cc: (this.form.cc || []).map((item) => {
            const isSms = method === 'sms'
            const phoneNumber = item?.mobile_number || item?.phone_number || null

            return {
              user_id: null,
              email: isSms ? null : item?.email || null,
              phone_number: isSms ? phoneNumber : null,
            }
          }),
        }
        const { delivery } = await this.messaging.send(payload)
        this.delivery = delivery
        this.form = {
          method,
          groupId: null,
          directSms,
          phoneNumber: this.failedSmsRecipients.join(', '),
          subject: '',
          message: this.failedSmsRecipients.length ? message : '',
          cc: [],
        }
        this.attachments = []
        if (!directSms && !this.partialEmailDelivery) {
          Notify.create({ type: 'positive', message: i18n.global.t('messaging.messageSaved') })
        }
      } catch (error) {
        const translation = error.response?.data?.error?.code === 'invalid_sms_phone'
          ? 'messaging.invalidSmsPhone'
          : 'messaging.messageSaveFailed'
        Notify.create({ type: 'negative', message: this.$t(translation) })
      } finally {
        this.sending = false
      }

      if (this.delivery) {
        try {
          await this.messaging.loadHistory()
        } catch {
          Notify.create({ type: 'negative', message: this.$t('messaging.loadError') })
        }
      }
    },
  },
})
</script>

<style scoped>
.history-sms {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.history-recipients {
  margin: 0 0 12px;
}

.history-recipients dt {
  font-weight: 500;
}

.history-recipients dd {
  margin: 0 0 4px;
  overflow-wrap: anywhere;
}

/* Keep QFile's invisible input out of the selected-file chip layout. */
.message-attachments :deep(input.q-field__input[type="file"]) {
  position: absolute;
}

.method-tabs-wrap {
  display: flex;
  flex-direction: column;
}

.method-tabs {
  justify-content: flex-start;
  border-bottom: 1px solid color-mix(in srgb, var(--app-border) 84%, transparent);
  padding: 0;
}

.method-tab {
  border-radius: 10px 10px 0 0;
  background: transparent;
  color: var(--app-muted);
  border: 1px solid transparent;
  border-bottom: 0;
  margin-right: 4px;
}

.method-tab.q-tab--active {
  background: var(--app-surface-strong);
  border-color: color-mix(in srgb, var(--app-border) 84%, transparent);
  color: var(--app-text);
}

.method-panel {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 18px;
  margin-top: -1px;
  border-radius: 0 12px 12px 12px;
  background: var(--app-surface-strong);
  border: 1px solid color-mix(in srgb, var(--app-border) 84%, transparent);
  border-top-color: transparent;
}

.recipients-preview-field :deep(.q-field__control::before) {
  border-style: dashed;
}

.recipients-preview-field :deep(.q-field__control) {
  min-height: 30px;
  background: color-mix(in srgb, var(--app-bg-elevated) 86%, var(--app-surface));
  color: var(--app-muted);
}

.recipients-preview-field :deep(.q-field__native) {
  min-height: 30px;
  padding-top: 1px;
  padding-bottom: 0;
  color: var(--app-muted);
}

.recipients-preview-field :deep(.q-field__label) {
  color: color-mix(in srgb, var(--app-muted) 88%, var(--app-text));
}

.recipients-preview-field :deep(.q-field__bottom) {
  color: var(--app-muted);
}

.group-add-button {
  background: color-mix(in srgb, var(--app-surface) 88%, transparent);
  border: 1px solid color-mix(in srgb, var(--app-border) 86%, transparent);
}

.group-item-actions,
.history-item-actions {
  display: flex;
  align-items: center;
  flex-wrap: nowrap;
  gap: 4px;
}
</style>
