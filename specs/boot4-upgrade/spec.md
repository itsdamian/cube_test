# 升級到 Spring Boot 4（Spring Framework 7）

Status: DRAFT

## Summary

後端目前在 Spring Boot 3.5.16（Spring Framework 6.2.19）。Boot 3.5 是 3.x 的最後一條線，Spring Framework 6.2.x 沒有修正 CVE-2026-47884 與 CVE-2026-47890 的版本；修正版只在 Spring Framework 7.0.9 以上（Boot 4.x，Maven Central 上已有 4.2.0）。目前用 `.trivyignore`（到期日 2027-03-11）暫時接受這兩個漏洞，因為本應用沒有 view 技術所以打不到。本 spec 把後端升到 Boot 4，移除例外。

## Goals

- 後端升到 Spring Boot 4.x（Spring Framework 7.0.9+），Trivy 不再需要這兩筆 ignore
- 所有現有測試（`./mvnw verify`）與驗收步驟（`docs/acceptance.md`）維持通過，行為不變
- 刪除 `.trivyignore` 中這兩筆，CI 的 CRITICAL 閘門在沒有例外下通過

## Non-Goals

- 新功能或 UI 變更
- 升級 Java 版本（維持 21），除非 Boot 4 強制要求
- 把 Dependabot 的「忽略主版本」規則改成全域開放；Boot 4 只在本 spec 手動升級

## Open Questions（plan 階段要查）

- Boot 4 / Spring Framework 7 的 breaking changes 對本專案的影響：Jakarta 版本、模組拆分（starter 名稱）、Jackson 版本、Spring Kafka / Kafka Streams 相容版本、Spring Data JPA / Hibernate 版本、Actuator / Micrometer
- 其他相依（Testcontainers、Awaitility、awssdk 等）是否要同步升級
- 期限：`.trivyignore` 到期日 2027-03-11；若來不及，到期前要重新評估並延長，不可默默延期

## Acceptance Criteria

1. `pom.xml` 的 Boot parent 為 4.x，`spring-webmvc` ≥ 7.0.9
2. `./mvnw verify` 全過；`docs/acceptance.md` 步驟全過
3. `.trivyignore` 不再含 CVE-2026-47884 / CVE-2026-47890，CI 的 `images` job 通過
4. dev 環境部署後 SSE、K 線、警示、Kafka Streams 行為與升級前一致

## Constraints

- 依專案流程：`/specify` 確認 → `/plan` → `/tasks` → `/implement`；plan 經你確認前不動程式碼
