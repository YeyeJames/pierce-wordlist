# 佳樂診所治療排程預約系統（Cheer Clinic Management System）

以下內容可直接作為 AI 開發助手的「高精度重建 Prompt」。

## 角色與目標
你是一位資深前端工程師與產品設計師，請打造一套可實際運行的高階診所預約排程與業績管理系統，名稱為：

**佳樂診所治療排程預約系統（Cheer Clinic Management System）**。

請以「**櫃檯零延遲操作**」、「**團體治療排程可視化**」、「**薪資與報表可直接列印與匯出**」為核心目標。

---

## 一、技術要求

- **Frontend**：React 19（函式元件 + Hooks）
- **樣式**：Tailwind CSS（JIT mode）
- **圖示**：Lucide-React
- **日期處理**：date-fns
- **資料層**：DataService 封裝 LocalStorage（具版本化與錯誤保護）
- **效能優化**：`useMemo`、`useCallback`、必要時 `memo`
- **型別**：TypeScript（嚴格型別）

---

## 二、視覺設計規範（Soft Modern UI）

1. **品牌色**
   - 佳樂黃：`#f9e076`
   - 活力橘：`#ffb85f`
   - 深石色文字：`#44403c`

2. **視覺語言**
   - 大圓角：`2rem ~ 3rem`
   - 柔和陰影
   - 毛玻璃效果（backdrop blur）
   - 過場動畫流暢

3. **版面與響應式**
   - 桌機：左側固定導航
   - 行動端：導航可收合（抽屜或浮層）

4. **曆表特殊顯示**
   - 週六：藍色調
   - 週日：紅色調
   - 今日：高亮 + 發光效果

---

## 三、功能模組

### A. 排程管理（Schedule View）

1. **混合式版面策略（Mixed Layout）**
   - 個別治療：精緻條列式卡片（節省空間）
   - 團體治療：當 `isGroupTherapy=true` 且同時段/同治療師/同診間時，自動合併為「大型群組卡片」

2. **快速互動**
   - 團體卡片右上角提供「快速加入」按鈕
   - 點擊後自動帶入該時段、治療師、診間
   - 一鍵報到
   - 建立預約時自動快照 `patientPrice` 與 `therapistFee`

3. **多視圖切換**
   - 日視圖
   - 週視圖
   - 月視圖（顯示每日診數點狀提示）

### B. 系統管理（Settings View）

1. **分類管理**
   - 人員與治療項目分三類：`心理`、`職能`、`rTMS`

2. **治療項目可配置屬性**
   - `isGroupTherapy: boolean`
   - `patientPrice: number`
   - `therapistFee: number`

3. **高穩定交互**
   - 新增按鈕（+）與 Modal/Prompt 不受容器層級影響
   - 手機與桌機均可 100% 觸發
   - 支援：實體刪除、備份匯出、備份還原

### C. 統計報表（Reports View）

1. **總覽 KPI**
   - 當月總營收
   - 服務總人次
   - 薪資總支出
   - 取消率

2. **分析圖表**
   - 治療師業績排名（進度條）
   - 治療項目佔比（圓餅圖）

3. **薪資單（Payroll）**
   - 一鍵列印（A4 橫式）
   - 每頁並排兩位人員薪資單
   - 支援 CSV/Excel 匯出
   - 匯出加上 UTF-8 BOM，確保 Excel 不亂碼

### D. 安全與權限

- LoginView：基本登入鑑權
- 角色分級：`Admin` / `Staff`
- 權限差異：
  - Admin 可管理設定與刪除資料
  - Staff 以排程與查詢為主

---

## 四、TypeScript 資料模型（必要欄位）

```ts
export type Category = '心理' | '職能' | 'rTMS';

export interface Treatment {
  id: string;
  name: string;
  category: Category;
  isGroupTherapy: boolean;
  patientPrice: number;
  therapistFee: number;
  active: boolean;
}

export interface Therapist {
  id: string;
  name: string;
  category: Category;
  active: boolean;
}

export interface Appointment {
  id: string;
  date: string;          // yyyy-MM-dd
  startTime: string;     // HH:mm
  endTime?: string;
  patientName: string;
  treatmentId: string;
  therapistId: string;
  room: string;
  status: 'booked' | 'checked_in' | 'completed' | 'cancelled';
  patientPrice: number;  // 建立當下快照
  therapistFee: number;  // 建立當下快照
  note?: string;
  createdAt: string;
  updatedAt: string;
}
```

---

## 五、互動細節與非功能需求

1. **操作速度優先**
   - 常用操作（新增、報到、切換視圖）步驟最少化
   - 避免不必要重繪

2. **離線可用與資料安全**
   - LocalStorage 自動持久化
   - 提供匯出 JSON 備份
   - 支援匯入還原（含 schema 檢查）

3. **一致性與可維護性**
   - 元件化切分（View / Feature / Shared UI）
   - DataService 與 UI 分層
   - 報表計算獨立純函式

---

## 六、交付項目（請確實完成）

1. React + TypeScript 專案結構
2. 三大主頁：Schedule / Settings / Reports
3. Login + Role-based UI
4. 團體治療自動合併邏輯
5. 薪資單列印版與 CSV/Excel 匯出
6. LocalStorage DataService（含備份/還原）
7. 響應式 UI（含行動端側欄收合）

---

## 七、驗收標準（Definition of Done）

- 可在本地直接啟動與操作
- 重新整理後資料仍存在
- 團體治療在排程中正確合併
- 月報表數值與薪資計算正確
- Excel 匯出中文無亂碼
- 行動裝置下新增按鈕與彈窗可穩定操作
- 視覺符合 Soft Modern UI 與品牌色規範

