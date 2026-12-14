<!-- 页脚 - 链接 -->
<template>
  <div class="footer-link">
    <div v-if="showBar" class="footer-bar">
      <span class="site-title">{{ site.title }}</span>
      <span class="site-desc">{{ site.description }}</span>
      <a href="/" class="to-home">了解更多</a>
    </div>
    <div class="footer-social">
      <a
        v-for="(item, index) in socialLinkData.first"
        :key="index"
        :href="item.link"
        target="_blank"
        class="social-link"
      >
        <template v-if="typeof item.icon === 'string'">
          <i :class="`iconfont icon-${item.icon}`"></i>
        </template>
        <template v-else>
          <span class="custom-icon" :style="{ '--icon': `url(${item.icon?.svg})` }" />
        </template>
      </a>
      <div class="logo" title="返回顶部" @click="smoothScrolling">
        <img :src="siteMeta.author.cover" alt="author" class="author" />
      </div>
      <a
        v-for="(item, index) in socialLinkData.second"
        :key="index"
        :href="item.link"
        target="_blank"
        class="social-link"
      >
        <template v-if="typeof item.icon === 'string'">
          <i :class="`iconfont icon-${item.icon}`"></i>
        </template>
        <template v-else>
          <span class="custom-icon" :style="{ '--icon': `url(${item.icon?.svg})` }" />
        </template>
      </a>
    </div>
    <div class="footer-sitemap">
      <div v-for="(item, index) in footer.sitemap" :key="index" class="sitemap-item">
        <span class="title">{{ item.text }}</span>
        <div class="links">
          <a
            v-for="(link, linkIndex) in item.items"
            :key="linkIndex"
            :href="link.link"
            :target="link.newTab ? '_blank' : null"
            class="link-text"
          >
            {{ link.text }}
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { smoothScrolling } from "@/utils/helper";

const { theme, site } = useData();
const { footer, siteMeta } = theme.value;
const props = defineProps({
  // 显示底栏
  showBar: {
    type: Boolean,
    default: true,
  },
});

// 社交链接数据
const socialLinkData = computed(() => {
  const halfLength = Math.ceil(footer.social.length / 2);
  const firstHalf = footer.social.slice(0, halfLength);
  const secondHalf = footer.social.slice(halfLength);
  return { first: firstHalf, second: secondHalf };
});
</script>

<style lang="scss" scoped>
.footer-link {
  width: 100%;
  max-width: 1200px;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  flex-direction: row;
  margin: 1rem auto;
  margin-bottom: 3rem;
  padding: 0 1rem;
  animation: show 0.3s backwards;
  .footer-bar {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-top: 2rem;
    .site-title {
      font-weight: bold;
      font-size: 22px;
    }
    .site-desc {
      margin: 0.6rem 0;
      font-weight: bold;
      font-size: 18px;
      color: var(--main-font-second-color);
    }
    .to-home {
      padding: 8px 16px;
      border-radius: 25px;
      margin-top: 8px;
      font-size: 14px;
      color: var(--main-font-color);
      background-color: var(--main-card-second-background);
      border: 1px solid var(--main-card-border);
      transition:
        color 0.3s,
        transform 0.3s,
        border-color 0.3s,
        background-color 0.3s;
      cursor: pointer;
      &:hover {
        color: var(--main-card-background);
        background-color: var(--main-color);
        transform: scale(1.1);
        border-color: var(--main-color);
      }
    }
  }
  .footer-social {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    margin-top: 2rem;
    .social-link {
        display: flex;
        justify-content: center;
        align-items: center;
        width: 32px;
        height: 32px;
        margin: 1rem 26px;
        border-radius: 50%;
        background-color: var(--main-font-color);
        transition:
          transform 0.3s,
          background-color 0.3s;
        .iconfont {
          font-size: 20px;
          color: var(--main-card-background);
        }
        // 自定义 svg 用作蒙版，颜色与 iconfont 图标一致，随主题切换
        .custom-icon {
          width: 18px;
          height: 18px;
          background-color: var(--main-card-background);
          -webkit-mask: var(--icon) center / contain no-repeat;
          mask: var(--icon) center / contain no-repeat;
        }
        &:hover {
          transform: scale(1.15);
          background-color: var(--main-color);
        }
        &:active {
          transform: scale(1);
        }
      }
      .logo {
        width: 60px;
        height: 60px;
        margin: 0 1rem;
        transition: transform 0.3s;
        cursor: pointer;
        img {
          width: 100%;
          height: 100%;
          border-radius: 50%;
          object-fit: cover;
        }
        &:hover {
          transform: scale(1.2);
        }
        &:active {
          transform: scale(1);
        }
      }
    @media (max-width: 768px) {
      .logo {
        display: none;
      }
    }
  }
  .footer-sitemap {
    width: 100%;
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: space-between;
    margin: 1rem 0;
    .sitemap-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      min-width: 160px;
      .title {
        display: inline-block;
        margin: 1rem 0;
        font-size: 16px;
        font-weight: bold;
        color: var(--main-font-second-color);
      }
      .links {
        display: flex;
        flex-direction: column;
        align-items: center;
        .link-text {
          color: var(--main-font-color);
          display: inline-block;
          max-width: 200px;
          width: max-content;
          margin: 4px 0;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
          padding: 8px;
          border-radius: 12px;
          transition:
            color 0.3s,
            background-color 0.3s;
          cursor: pointer;
          &:hover {
            color: var(--main-color);
            background-color: var(--main-color-bg);
          }
        }
      }
    }
  }
}
</style>
