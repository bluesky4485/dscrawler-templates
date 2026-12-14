# 舟企采交易信息·每日增量（2页）

舟企采平台（zqczhcgfwpt.etrading.cn）交易信息每日增量采集：浏览器翻页抓取最新 2 页列表（≈30 条）→ 纯 HTTP 静态解析详情页取正文全文与原始 HTML → 按 detailUrl 主键 upsert 写入 SQLite 表 trade_info_detail_full（不清表，历史数据累积保留）。
