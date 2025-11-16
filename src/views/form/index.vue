<template>
  <div class="form-page">
    <van-nav-bar title="活动报名" left-arrow @click="$router.back()" />
    <van-form @submit="onSubmit">
      <van-field
        v-model="name"
        name="name"
        label="姓名"
        placeholder="请输入您的姓名"
        :rules="[{ required: true, message: '请输入姓名' }]"
      />
      <van-field
        v-model="phone"
        name="phone"
        label="电话"
        placeholder="请输入手机号码"
        type="tel"
        :rules="[
          { required: true, message: '请输入手机号' },
          { pattern: /^1[3-9]\d{9}$/, message: '手机号格式错误' }
        ]"
      />
      <van-field
        v-model="address"
        name="address"
        label="收货地址"
        placeholder="请输入收货地址"
        :rules="[{ required: true, message: '请输入收货地址' }]"
        type="textarea"
        rows="3"
      />
      <van-button type="primary" block native-type="submit" class="submit-btn"
        >提交报名</van-button
      >
    </van-form>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { showSuccessToast, showFailToast } from "vant";
import "vant/es/toast/style"; // 添加这一行导入样式
// 修改为正确的导入方式
import * as AV from "leancloud-storage";

// 初始化 LeanCloud
AV.init({
  appId: "6E8MxtK8gEdhO8gyer5CDKhq-gzGzoHsz",
  appKey: "W5OIDJxOkjmtXCS6uVP22mZk",
  serverURL: "https://6e8mxtk8.lc-cn-n1-shared.com"
});

const name = ref("");
const phone = ref("");
const address = ref("");

// 提交表单到云数据库
const onSubmit = async () => {
  try {
    // 创建数据表（表名自动创建为 ActivitySignup）
    const ActivitySignup = AV.Object.extend("ActivitySignup");
    const signup = new ActivitySignup();

    // 保存表单数据
    signup.set("name", name.value);
    signup.set("phone", phone.value);
    signup.set("address", address.value);
    signup.set("createTime", new Date());

    await signup.save(); // 提交到云数据库
    // 修改showSuccessToast的调用方式（可选，两种方式都可以）
    // 方式1：与项目其他地方保持一致，直接传入字符串
    showSuccessToast("报名成功！数据已保存");

    // 清空表单
    name.value = "";
    phone.value = "";
    address.value = "";
  } catch (error) {
    showFailToast("提交失败，请重试");
    console.error("存储失败：", error);
  }
};
</script>

<style scoped>
.form-page {
  background: #f5f5f5;
  min-height: 100vh;
}
.submit-btn {
  margin: 20px auto; /* 修改这一行，将左右margin改为auto */
  max-width: 95%; /* 可选：设置最大宽度，避免在大屏幕上按钮过宽 */
  min-width: 90%;
  width: fit-content; /* 可选：让按钮宽度适应内容，而不是占满整行 */
}
van-field {
  background: #fff;
  margin-bottom: 1px;
}
</style>
