<template>
  <div class="project-form-container">
    <el-form ref="refForm" :model="modelValue" label-position="right" label-width="145px">
      <el-form-item prop="name" :label="_t('项目名称')" :rules="getRequiredRules({
        trigger: 'change',
        message: _t('请输入')
      })">
        <el-input v-model="modelValue.name" maxlength="30" show-word-limit :placeholder="_t('项目名称')" />
      </el-form-item>
      <el-form-item prop="corpName" :label="_t('公司名称')" :rules="getRequiredRules({
        trigger: 'change',
        message: _t('请输入')
      })">
        <el-input v-model="modelValue.corpName" maxlength="30" show-word-limit :placeholder="_t('公司名称')" />
      </el-form-item>
      <el-form-item prop="notes" :label="_t('备注')">
        <el-input v-model="modelValue.notes" type="textarea" :placeholder="_t('备注')" maxlength="200"
          :autosize="{ minRows: 2 }" show-word-limit />
      </el-form-item>
    </el-form>
  </div>
</template>

<script lang="ts">
export default defineComponent({
  name: 'ProjectForm',
  props: {
    modelValue: {
      type: Object,
      default() {
        return {}
      }
    }
  },
  setup(props) {
    const { proxy } = useCurrentInstance()

    console.log(props.modelValue)

    const refForm = ref()

    const validateRules = async () => {
      return new Promise((resolve) => {
        refForm.value.validate((valid: boolean) => {
          if (valid) {
            resolve(true)
          } else {
            resolve(false)
          }
        })
      })
    }

    return {
      refForm,
      validateRules
    }
  }
})
</script>

<style lang="scss" scoped>
.project-form-container {

  .footer-button-list {
    display: flex;
    justify-content: flex-end;
  }
}
</style>
