<template>
  <div class="user-account-login" :class="[
    'bgimage-images-logo-background-jpg',
    'bg-no-repeat bg-cover'
  ]">
    <div class="user-account-nav">
      <div class="nav-left">
        <div class="nav-logo" :class="[
          'bgimage-images-i18n-svg',
          'bg-no-repeat bg-contain bg-center',
        ]"></div>
        <div class="nav-circle"></div>
        <div class="nav-title">
          {{ _t('i18n 启动项目') }}
        </div>
      </div>
      <div class="nav-right">
        <Translations />
      </div>
    </div>
    <div class="user-account-body">
      <UserAccountContainerLayout v-bind="configLogin" :form-data="formData" @on-submit="onSubmit">
        <template #titleIcon>
          <img src="@/assets/images/pinia.svg" alt="">
          <!-- <el-icon>
            <Promotion />
          </el-icon> -->
        </template>
      </UserAccountContainerLayout>
    </div>
    <FooterCustom />
  </div>
</template>

<script lang="ts">
import { useI18n } from 'vue-i18n'
import { Promotion } from '@element-plus/icons-vue'

import UserAccountContainerLayout from '@/modules/UserAccount/components/ContainerLayout.vue'

import Translations from '@/locales/Translations.vue'

import Cookie from 'js-cookie'
import { useUserAccountStore } from '@/modules/UserAccount/store'
import { ElMessage } from 'element-plus'

export default defineComponent({
  name: 'UserAccountLogin',
  components: {
    UserAccountContainerLayout,
    Promotion,
    Translations
  },
  setup() {
    const { proxy } = useCurrentInstance()

    const userAccountStore = useUserAccountStore()
    const route = useRoute()
    const router = useRouter()

    const isLoading = ref(true)
    const inputErrorEmail = ref('')
    const inputErrorPassword = ref('')
    const formData = reactive({
      email: 'vite.admin@gmail.com',
      password: '123456'
    })

    const localeInject = useI18n()

    const configLogin = computed(() => {
      return {
        title: localeInject.t('欢迎登录'),
        actionList: [
          {
            attrs: {
              type: 'primary',
              loading: isLoading.value,
              size: 'large'
            },
            text: localeInject.t('登录'),
            on: {
              click(refForm: any) {
                onSubmit(refForm)
              }
            }
          }
        ],
        formConfig: [
          {
            attrs: {
              prop: 'email',
              error: inputErrorEmail.value,
              rules() {
                return [
                  proxy.getRequiredRules({
                    trigger: 'change',
                    message: localeInject.t('请填写邮箱')
                  }), proxy.getValidatorRules('', 'blur', {
                    type: 'email',
                    message: localeInject.t('请输入正确的邮箱地址')
                  })
                ]
              }
            },
            label: localeInject.t('邮箱'),
            prefixIcon: h('span', {
              class: 'text-16px i-ic:baseline-mail-lock'
            }),
            placeholder: localeInject.t('请填写邮箱')
          },
          {
            attrs: {
              prop: 'password',
              error: inputErrorPassword.value,
              rules() {
                return proxy.getRequiredRules({
                  trigger: 'change',
                  message: localeInject.t('请填写密码')
                })
              }
            },
            link: {
              text: `${ localeInject.t('忘记密码') }?`,
              click() {
                console.log(proxy, localeInject.t('忘记密码'))
                ElMessage({
                  type: 'success',
                  message: localeInject.t('忘记密码')
                })
              }
            },
            type: 'password',
            label: localeInject.t('密码'),
            prefixIcon: h('span', {
              class: 'text-16px i-ri:lock-password-fill'
            }),
            placeholder: localeInject.t('请填写密码')
          }
        ]
      }
    })

    function setLoading(loading = false) {
      isLoading.value = loading
    }

    function onSubmit(refForm: any) {
      if (isLoading.value) return

      refForm.validate(async (valid: boolean) => {
        if (!valid) return
        inputErrorEmail.value = ''
        inputErrorPassword.value = ''

        setLoading(true)
        const { error, data, msg } = await userAccountStore.login(formData)
        if (error) {
          inputErrorEmail.value = ' '
          inputErrorPassword.value = msg as string
          setLoading(false)
          return
        }

        Cookie.set('token', data!.user.token)
        router
          .replace(`/${ route.params.locale || '' }`)
          .then(() => {
            ElMessage({
              type: 'success',
              message: localeInject.t('登录成功')
            })
          })
          .catch(() => { })
      })
    }

    setLoading(true)
    onMounted(() => {
      nextTick(() => {
        setLoading(false)
      })
    })

    return {
      isLoading,
      inputErrorEmail,
      inputErrorPassword,
      formData,
      configLogin,

      setLoading,
      onSubmit
    }
  }
})

</script>

<style lang="scss" scoped>
.user-account-login {
  position: relative;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: #f0f2f5;

  .user-account-nav {
    display: flex;
    justify-content: space-between;
    color: #f0f2f5;
    padding: 0 16px;
    box-shadow: 0 -3px 8px 3px #727272;

    // box-shadow: 0 1px 4px 3px rgb(0 21 41 / 8%);

    background-color: rgba(#8d8b89, 30%);

    .nav-left,
    .nav-right {
      display: flex;
      height: 48px;
      align-items: center;
    }

    .nav-logo {
      width: 32px;
      height: 32px;
      border-radius: 3px;
    }

    .nav-circle {
      width: 6px;
      height: 6px;
      margin: 0 10px;
      border-radius: 50%;
      background: #f0f2f5;
    }

    .nav-title {
      font-size: 18px;
      font-weight: 500;
      line-height: 25px;
    }
  }

  .user-account-body {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }
}

@media screen and (width <=600px) {

  .user-account-container-layout {
    justify-content: center;

    .user-account-nav {
      left: 0;
      right: 0;
      margin: auto;
      justify-content: center;
    }
  }
}
</style>
