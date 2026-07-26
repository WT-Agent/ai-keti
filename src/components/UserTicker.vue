<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****3319 完成了国自然青年基金科学问题提炼与技术路线图"
  },
  {
    "text": "用户 189****7011 生成了教育部人文社科项目文献综述与创新点"
  },
  {
    "text": "用户 133****1290 完成了省科技厅重点研发计划申报书撰写"
  },
  {
    "text": "用户 156****4522 优化了生物医药课题研究基础与预期成果规划"
  },
  {
    "text": "用户 178****8990 生成了高校青年教师立项申报自查总结"
  }
]);
</script>
