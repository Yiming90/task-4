<template>
  <div class="login">
    <h1>登录页面</h1>
    <el-card class="login-card">
      <el-form :model="loginForm" label-width="80px">
        <el-form-item label="用户名">
          <el-input v-model="loginForm.username" placeholder="请输入用户名"></el-input>
        </el-form-item>
        <el-form-item label="密码">
          <el-input v-model="loginForm.password" type="password" placeholder="请输入密码"></el-input>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleLogin">登录</el-button>
          <el-button @click="resetForm">重置</el-button>
        </el-form-item>
      </el-form>
    </el-card>
  </div>
</template>

<script>
import { mapMutations } from 'vuex'

export default {
  name: 'Login',
  data() {
    return {
      loginForm: {
        username: '',
        password: ''
      }
    }
  },
  methods: {
    ...mapMutations(['login']),
    handleLogin() {
      if (this.loginForm.username && this.loginForm.password) {
        this.login()
        this.$message.success('登录成功！')
        this.$router.push('/')
      } else {
        this.$message.error('请输入用户名和密码！')
      }
    },
    resetForm() {
      this.loginForm = {
        username: '',
        password: ''
      }
    }
  }
}
</script>

<style scoped>
.login {
  padding: 50px;
}

.login-card {
  max-width: 400px;
  margin: 0 auto;
}
</style>