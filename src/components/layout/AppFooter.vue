<script setup lang="ts">
const copyrightYear = new Date().getFullYear();
const appVersion = __APP_VERSION__;
</script>

<template>
  <footer class="footer">
    <div class="shell-container footer-inner">
      <span class="copyright"
        >© {{ copyrightYear }}
        <a
          href="https://springxiong.cn/"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="春天熊的个人网站"
          >SpringXiong</a
        ></span
      >
      <div class="footer-meta">
        <span>
          <a
            href="https://github.com/springxiong2020/tiny-desk"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="小桌的 GitHub 链接"
            >TinyDesk</a
          >
          <span class="version">&nbsp;v{{ appVersion }}</span></span
        >
      </div>
    </div>
  </footer>
</template>
