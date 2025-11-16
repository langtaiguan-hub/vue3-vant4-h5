<template>
  <div class="home">
    <!-- 促销轮播图 -->
    <van-swipe class="swipe" :autoplay="3000" indicator-color="#fff">
      <van-swipe-item>
        <img
          src="https://picsum.photos/800/400?1"
          alt="促销图1"
          class="swipe-img"
        />
        <div class="swipe-text">中秋限时特惠 全场8折起</div>
      </van-swipe-item>
      <van-swipe-item>
        <img
          src="https://picsum.photos/800/400?2"
          alt="促销图2"
          class="swipe-img"
        />
        <div class="swipe-text">满200减50 满500减150</div>
      </van-swipe-item>
    </van-swipe>

    <!-- 商品卡片列表 -->
    <div class="goods-title">热门推荐</div>
    <van-grid column-num="2" class="goods-grid">
      <van-grid-item v-for="(item, idx) in goodsList" :key="idx">
        <van-card :thumb="item.img" :title="item.name" :price="item.price">
          <van-button type="primary" size="mini" class="buy-btn"
            >立即抢购</van-button
          >
        </van-card>
      </van-grid-item>
    </van-grid>

    <!-- 跳转表单按钮 -->
    <van-button type="primary" class="form-btn" @click="$router.push('/form')">
      预约报名锁定优惠
    </van-button>
  </div>
</template>

<script setup>
import { ref } from "vue";
// 假商品数据
const goodsList = ref([
  {
    name: "无线蓝牙耳机",
    price: "199.00",
    img: "https://picsum.photos/300/300?a"
  },
  { name: "智能手表", price: "399.00", img: "https://picsum.photos/300/300?b" },
  {
    name: "便携充电宝",
    price: "89.00",
    img: "https://picsum.photos/300/300?c"
  },
  {
    name: "桌面无线充电器",
    price: "129.00",
    img: "https://picsum.photos/300/300?d"
  }
]);
</script>

<style scoped>
.swipe {
  height: 200px;
}
.swipe-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.swipe-text {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 10px;
  color: #fff;
  background: rgba(0, 0, 0, 0.5);
}
.goods-title {
  padding: 15px;
  font-size: 16px;
  font-weight: 600;
}
.goods-grid {
  padding: 0 15px;
  gap: 15px;
}
.buy-btn {
  position: absolute;
  bottom: 10px;
  right: 10px;
}
.form-btn {
  margin: 20px 15px;
}
</style>
