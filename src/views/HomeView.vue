<template>
  <div class="home">
    <h1>Home | About | Login</h1>
    
    <!-- 状态1: 已经登录 (Store.state.isLogin===true) -->
    <div v-if="isLogin" class="status-1">
      <h2 style="color: orange;">状态1</h2>
      <p>已经登录！</p>
      <el-button type="danger" @click="handleLogout">退出登录</el-button>
    </div>
    
    <!-- 状态2: 尚未登录，请前往登录Login -->
    <div v-else class="status-2">
      <h2 style="color: orange;">状态2</h2>
      <p>尚未登录，请前往登录Login</p>
      <p style="font-size: 14px; color: #666;">（点击上下的 login 都应该可以跳转）</p>
      <el-button type="primary" @click="goToLogin">登录</el-button>
    </div>
  </div>
</template>

<script>
import { mapState, mapMutations } from 'vuex'

export default {
  name: 'HomeView',
  computed: {
    ...mapState(['isLogin'])
  },
  methods: {
    ...mapMutations(['logout']),
    handleLogout() {
      this.logout()
      this.$message.success('已退出登录！')
    },
    goToLogin() {
      this.$router.push('/login')
    }
  }
}
</script>

<style scoped>
.home {
  padding: 20px;
}

.status-1, .status-2 {
  margin: 30px 0;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
</style>