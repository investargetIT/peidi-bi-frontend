<script setup lang="ts">
import { ref, reactive } from "vue";
import { ElMessage } from "element-plus";
import { downloadDyDetailSummary } from "@/api/douyin";
import dayjs from "dayjs";
import { Download } from "@element-plus/icons-vue";
import { saveAs } from "file-saver";
import ConfigSelector from "../configSelector/index.vue";

// 默认日期范围：上个月整月
const lastMonth = dayjs().subtract(1, "month");
const defaultStartDate = lastMonth.startOf("month").format("YYYY-MM-DD");
const defaultEndDate = lastMonth.endOf("month").format("YYYY-MM-DD");

const formData = reactive({
  startDate: defaultStartDate,
  endDate: defaultEndDate
});

// 配置 id（与其它 tab 共享，存 localStorage）
const configId = ref<number | string | null>(
  (() => {
    const raw = localStorage.getItem("douyin-active-config");
    if (!raw) return null;
    const num = Number(raw);
    return Number.isNaN(num) ? null : num;
  })()
);

const downloading = ref(false);

// 从 blob 响应里读后端返回的报错（blob 化了以后直接读文字）
const readBlobError = async (blob: Blob) => {
  try {
    const text = await blob.text();
    const json = JSON.parse(text);
    return json?.msg || text;
  } catch {
    return "";
  }
};

const handleDownload = async () => {
  if (!formData.startDate || !formData.endDate) {
    ElMessage.warning("请选择开始日期和结束日期");
    return;
  }
  if (formData.startDate > formData.endDate) {
    ElMessage.warning("开始日期不能晚于结束日期");
    return;
  }
  if (
    configId.value === null ||
    configId.value === undefined ||
    configId.value === ""
  ) {
    ElMessage.warning("请先选择费用配置");
    return;
  }
  downloading.value = true;
  try {
    const res: any = await downloadDyDetailSummary({
      startDate: formData.startDate,
      endDate: formData.endDate,
      configId: configId.value
    });
    // 响应拦截器已返回 response.data，即 Blob
    const blob: Blob = res instanceof Blob ? res : new Blob([res]);
    // 后端业务异常时会以 JSON 形式返回 500，这里识别出来提示，不下载坏文件
    if (blob.type && blob.type.includes("json")) {
      ElMessage.error((await readBlobError(blob)) || "导出失败");
      return;
    }
    saveAs(
      blob,
      `抖音详细数据汇总_${formData.startDate}_${formData.endDate}.xlsx`
    );
    ElMessage.success("导出成功");
  } catch (error: any) {
    // axios 对非 2xx 走 catch，此时 error.response.data 也是 Blob
    const errBlob = error?.response?.data;
    const msg = errBlob instanceof Blob ? await readBlobError(errBlob) : "";
    ElMessage.error(msg || error?.message || "导出失败");
  } finally {
    downloading.value = false;
  }
};
</script>

<template>
  <div class="dy-detail-summary">
    <el-card class="search-card" shadow="never">
      <el-form :model="formData" :inline="true">
        <el-form-item label="开始日期" required>
          <el-date-picker
            v-model="formData.startDate"
            type="date"
            placeholder="选择开始日期"
            value-format="YYYY-MM-DD"
            class="date-picker"
          />
        </el-form-item>
        <el-form-item label="结束日期" required>
          <el-date-picker
            v-model="formData.endDate"
            type="date"
            placeholder="选择结束日期"
            value-format="YYYY-MM-DD"
            class="date-picker"
          />
        </el-form-item>
        <el-form-item label="费用配置">
          <ConfigSelector v-model="configId" />
        </el-form-item>
        <el-form-item>
          <el-button
            type="primary"
            :loading="downloading"
            color="#217346"
            @click="handleDownload"
          >
            <el-icon><Download /></el-icon>
            {{ downloading ? "正在生成…" : "下载 Excel" }}
          </el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <el-card class="tips-card" shadow="never">
      <div class="tips-title">说明</div>
      <ul class="tips-list">
        <li>
          列序与人工表模板《抖音数据模板.xlsx》完全一致（18
          列：订单提交时间、店铺、商家编码、货品编号、货品名称、品牌、货品数量、子单应收金额、达人ID、达人昵称、平台货品ID、平台规格ID、财务总成本、流量来源、达人站外佣金、达人站内佣金、自营/达人、spu）。
        </li>
        <li>
          口径与「抖音周报 / 利润表 / 抖音考核」完全同源，可用于逐行核对。
        </li>
        <li>
          子单应收金额即含税收入；赠品行（无平台货品ID）子单应收记
          0、只计财务总成本。
        </li>
        <li>
          数据量为订单明细级，单月约 18
          万行，导出需要几十秒，请耐心等待；建议按天或按周导出来核对。
        </li>
      </ul>
    </el-card>
  </div>
</template>

<style scoped>
.dy-detail-summary {
  padding: 20px;
}

.search-card {
  margin-bottom: 20px;
}

.date-picker {
  --el-date-editor-width: 180px;

  width: 180px;
}

.tips-card {
  background: #f5f7fa;
}

.tips-title {
  padding-left: 8px;
  margin-bottom: 10px;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  border-left: 3px solid #409eff;
}

.tips-list {
  padding-left: 20px;
  margin: 0;
  font-size: 13px;
  line-height: 1.9;
  color: #606266;
}
</style>
