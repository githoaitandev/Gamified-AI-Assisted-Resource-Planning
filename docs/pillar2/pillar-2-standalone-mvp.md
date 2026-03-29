# Pillar 2 Standalone MVP

Tài liệu này tách riêng `Pillar 2` khỏi scope tổng thể ban đầu của GAIARP để phục vụ phase đầu tiên theo hướng MVP.

Mục tiêu:
- Làm rõ `Pillar 2` khi triển khai độc lập sẽ là gì.
- Giảm bớt các phần hiện đang bị out-of-scope hoặc quá rộng trong `proposal.md` và `business-spec.md`.
- Cung cấp một `Swimlane Flowchart` để đưa vào slide hoặc tài liệu trình bày.
- Xác định rõ `input`, `process`, `output`.
- Liệt kê các `stack/tech` thực sự cần dùng cho Pillar 2 phase đầu, lấy từ danh sách stack tổng hợp của hệ thống ban đầu.

Tham chiếu nền:
- [proposal.md](c:/Users/PC/Projects/hackday/Gamified-AI-Assisted-Resource-Planning/docs/proposal.md)
- [business-spec.md](c:/Users/PC/Projects/hackday/Gamified-AI-Assisted-Resource-Planning/docs/business-spec.md)
- [architecture-overview.md](c:/Users/PC/Projects/hackday/Gamified-AI-Assisted-Resource-Planning/docs/architecture-overview.md)

---

## 1. Vấn Đề Của Pillar 2 Trong Scope Ban Đầu

Trong scope tổng thể ban đầu, `Pillar 2` được mô tả là:
- aggregate data từ GitHub + Slack,
- infer 5-layer developer profile,
- tính project-developer match score,
- đề xuất team composition,
- hỗ trợ WFU enhancement,
- và còn chạm sang performance/growth evaluation.

Khi đứng một mình ở phase đầu, phạm vi này quá rộng vì đang trộn:
- data collection,
- people insights,
- staffing recommendation,
- performance review,
- và một phần logic planning của các pillar khác.

Nếu giữ nguyên toàn bộ phần đó cho MVP, rủi ro là:
- pitch bị loãng,
- demo khó hiểu trong thời gian ngắn,
- nghiệp vụ KPI/performance bị hỏi sâu nhưng spec chưa định nghĩa đủ,
- scope kỹ thuật vượt quá khả năng hoàn thành nhanh.

---

## 2. Định Nghĩa Lại Pillar 2 Cho Phase Đầu

### 2.1 Định Vị Đề Xuất

`Pillar 2` ở phase đầu nên được định vị là:

`AI-Assisted Developer Feedback Engine`

Hoặc:

`AI-Assisted Resource Insight Engine`

### 2.2 Mô Tả Ngắn Gọn

`Pillar 2` độc lập là một hệ thống thu thập tín hiệu làm việc từ GitHub, Slack, và Confluence; phân tích xu hướng cộng tác và thực thi; tạo insight report/KPT draft; và đề xuất hành động cải thiện để con người xác nhận.

### 2.3 Nguyên Tắc Vận Hành

- AI không tự chấm KPI cuối cùng.
- AI không tự ra quyết định promotion/retention.
- AI chỉ hỗ trợ:
  - collect,
  - summarize,
  - detect patterns,
  - recommend actions,
  - draft review.
- Kết luận chính thức vẫn phải được `human confirm`.

### 2.4 Predefined Source Scope

Đối với phase đầu, có thể giả định rằng mỗi `team` hoặc `project` đã có một cấu hình nguồn dữ liệu được định nghĩa sẵn và duy trì ổn định trong suốt vòng đời dự án, trừ khi có thay đổi quản trị.

Cấu hình này có thể bao gồm:
- team hoặc project owner,
- GitHub organization hoặc repository list,
- Slack workspace và target channels,
- Confluence space hoặc root parent page,
- danh sách member liên quan.

Như vậy, hệ thống không cần tái định nghĩa phạm vi dữ liệu ở mỗi đợt collect. Thay vào đó, hệ thống sẽ đọc từ cấu hình scope đã có sẵn.

### Keyword Đề Xuất

Keyword phù hợp nhất để dùng xuyên suốt trong tài liệu là:

`Predefined Source Scope`

Định nghĩa ngắn:

`Predefined Source Scope` là cấu hình nguồn dữ liệu đã được gán sẵn cho từng team hoặc project, được tái sử dụng cho các lần collect sau thay vì xác định lại thủ công mỗi lần.

---

## 3. Mục Tiêu MVP

Pillar 2 phase đầu cần tập trung vào một giá trị rất rõ:

`Biến dữ liệu làm việc rời rạc thành feedback có cấu trúc và có thể hành động được.`

Điều người dùng nhận được trong MVP không phải là:
- full HR analytics,
- project staffing optimization,
- KPI automation,

mà là:
- strengths,
- recurring issues,
- collaboration trends,
- KPT summary,
- recommended actions,
- review draft để manager xác nhận.

---

## 4. Functional Flow Mới Khi Triển Khai Độc Lập

Thay vì flow cũ:

`Project Analysis -> HR Analysis -> Planning Board -> Execution`

Flow mới của `Pillar 2 Standalone MVP` là:

1. Chọn đối tượng phân tích
2. Tải `Predefined Source Scope`
3. Thu thập dữ liệu từ các nguồn đã được định nghĩa
4. Chuẩn hóa và trích xuất tín hiệu
5. AI phân tích pattern và xu hướng
6. Sinh insight report và KPT/review draft
7. Manager/Lead xác nhận hoặc chỉnh sửa
8. Xuất feedback cuối cùng và action list

### 4.1 Nguyên Tắc Scope Discovery Cho Môi Trường Quản Lý Chặt

Đối với môi trường quản lý dự án chặt chẽ, phase đầu của `Pillar 2` không nên bắt đầu bằng cách quét toàn bộ `department`.

Thay vào đó, chiến lược phù hợp hơn là:

`team-scoped candidate graph`

Ý tưởng là hệ thống sẽ:
- lấy `team` làm đối tượng mặc định để phân tích,
- đọc `Predefined Source Scope` của team hoặc project,
- tự động xây `candidate graph` từ các nguồn dữ liệu đã được định nghĩa sẵn,
- đề xuất phạm vi collect phù hợp,
- sau đó để manager/lead xác nhận nhanh.

### Vì Sao Cách Này Phù Hợp Hơn Department-Wide Scanning

- `Better relevance`
  - dữ liệu gắn sát với team đang cần review hơn
- `Lower noise`
  - ít kéo vào repo, channel, page không liên quan
- `Clearer governance boundaries`
  - dễ giới hạn quyền truy cập và phạm vi dữ liệu
- `Easier human validation`
  - manager dễ hiểu vì sao hệ thống chọn đúng phạm vi đó

### Kết Luận Áp Dụng Cho MVP

`For tightly managed project environments, a team-scoped candidate graph is preferable to department-wide scanning because it provides better relevance, lower noise, clearer governance boundaries, and easier human validation.`

Bản diễn giải tiếng Việt:

`Trong môi trường quản lý dự án chặt, candidate graph theo team phù hợp hơn quét toàn bộ department vì dữ liệu liên quan hơn, ít nhiễu hơn, ranh giới quản trị rõ hơn, và con người xác nhận dễ hơn.`

---

## 5. Swimlane Flowchart

Mermaid dưới đây dùng kiểu `flowchart` với các `subgraph` như swimlane để thể hiện rõ vai trò của từng bên.

```mermaid
flowchart LR

  subgraph L1["Data Sources"]
    TEAM["Team Scope
    default analysis subject"]
    PSS["Predefined Source Scope
    repos / channels / root pages"]
    GH["GitHub Data
    commits / PRs / reviews / issues"]
    SL["Slack Data
    threads / replies / mentions"]
    CF["Confluence Data
    pages / authors / edits"]
    CTX["Review Context
    team / developer / time range"]
  end

  subgraph L2["Pillar 2 System"]
    SEL["Select Analysis Scope
    default = team"]
    LOAD["Load Predefined Source Scope"]
    GRAPH["Build Team-Scoped Candidate Graph
    from configured sources"]
    COL["Collect Raw Data
    from configured sources"]
    NORM["Normalize & Aggregate Signals"]
    PACK["Prepare Insight Package"]
    SAVE["Save Draft Report"]
    FINAL["Publish Final Feedback"]
  end

  subgraph L3["AI Analysis"]
    EXT["Extract Signals
    delivery / review / collaboration"]
    ANA["Analyze Patterns & Trends"]
    DRAFT["Generate Draft
    summary / KPT / recommendations"]
  end

  subgraph L4["Manager / Lead"]
    REV["Review Draft"]
    EDIT["Edit / Confirm / Reject"]
    ACT["Use in 1:1 / retrospective / coaching"]
  end

  TEAM --> SEL
  CTX --> SEL
  PSS --> LOAD
  SEL --> LOAD
  LOAD --> GRAPH
  GH --> GRAPH
  SL --> GRAPH
  CF --> GRAPH
  GRAPH --> COL
  COL --> NORM
  NORM --> EXT
  EXT --> ANA
  ANA --> DRAFT
  DRAFT --> PACK
  PACK --> SAVE
  SAVE --> REV
  REV --> EDIT
  EDIT -->|Confirmed| FINAL
  EDIT -->|Needs revision| REV
  FINAL --> ACT
```

### Ý Nghĩa Của Flowchart

Flowchart này nhấn mạnh 4 điểm:
- `input` đến từ nguồn dữ liệu và review context.
- `Predefined Source Scope` là cấu hình nền đã được định nghĩa sẵn.
- `AI` làm phần phân tích và tạo draft.
- `manager/lead` là bên xác nhận cuối trước khi feedback được dùng chính thức.

Đây là điểm khác biệt quan trọng so với một hệ thống tự động đánh giá KPI.

---

## 6. Input, Process, Output Của Pillar 2 Độc Lập

## 6.1 Input

### Input Chính
- `Team scope`
  - đối tượng mặc định của phase đầu
  - là điểm neo để hệ thống đọc cấu hình source scope đã có
- `Predefined Source Scope`
  - GitHub organization hoặc repository list
  - Slack workspace / target channels
  - Confluence space / root parent page
  - danh sách member hoặc owner liên quan
  - được tái sử dụng qua nhiều lần collect nếu không có thay đổi
- `GitHub data`
  - commit history
  - pull requests
  - code review comments
  - issue activity
- `Slack data` nếu available
  - thread responses
  - mentions
  - collaboration cadence
  - cross-team interaction
- `Confluence data` nếu available
  - page authorship
  - edit history
  - knowledge sharing traces
- `Review context` tùy chọn
  - monthly feedback
  - sprint retrospective
  - 1:1 coaching
  - pre-review preparation

### Input Bị Loại Khỏi Phase Đầu
- project requirements vector từ Pillar 1
- staffing constraints từ Pillar 3
- WFU factors dùng cho allocation
- scenario/execution data của Pillar 4
- tái định nghĩa thủ công source scope ở mỗi đợt collect

---

## 6.2 Process

### Bước 1. Scope Selection
- Người dùng chọn `team` làm phạm vi mặc định.
- Có thể drill-down sang developer nếu cần.

### Bước 2. Load Predefined Source Scope
- Hệ thống đọc `Predefined Source Scope` đã được cấu hình cho team hoặc project.
- Scope này được xem là dữ liệu nền ổn định trong vòng đời dự án, trừ khi có thay đổi quản trị.

### Bước 3. Build Candidate Graph
- Hệ thống xây `candidate graph` theo team từ các nguồn đã được định nghĩa sẵn.
- Tự động gom các thực thể liên quan:
  - repos GitHub,
  - channels/threads Slack,
  - pages/spaces Confluence,
  - members có hoạt động liên quan.
- Mục tiêu là đề xuất phạm vi collect có liên quan nhất thay vì quét toàn bộ department hoặc tái cấu hình thủ công mỗi lần.

### Bước 4. Data Collection
- Hệ thống lấy dữ liệu từ tất cả nguồn liên quan đã được định nghĩa trong `Predefined Source Scope`.
- GitHub là nguồn chính.
- Slack là nguồn bổ sung nếu có quyền và tích hợp.
- Confluence là nguồn bổ sung nếu có.

### Bước 5. Signal Extraction
- Chuyển dữ liệu thô thành tín hiệu có ý nghĩa.
- Ví dụ:
  - review participation
  - response cadence
  - requirement clarification behavior
  - support/mentoring signals
  - delivery consistency

### Bước 6. AI Insight Analysis
- AI tổng hợp xu hướng lặp lại.
- Chia thành:
  - strengths,
  - concerns,
  - recurring patterns,
  - growth opportunities.

### Bước 7. Draft Generation
- Sinh:
  - insight summary,
  - KPT draft,
  - recommended actions,
  - review draft.

### Bước 8. Human Confirmation
- Manager/Lead xem lại.
- Sửa câu chữ nếu cần.
- Loại bỏ insight không đúng context.
- Xác nhận nội dung cuối cùng.

### Bước 9. Finalization
- Xuất bản feedback.
- Dùng cho:
  - 1:1,
  - retrospective,
  - coaching follow-up,
  - review preparation.

---

## 6.3 Output

### Output Chính
- `Insight summary`
  - tóm tắt nhanh điểm mạnh và điểm cần chú ý
- `Recurring patterns`
  - các xu hướng lặp lại trong cách làm việc
- `KPT draft`
  - Keep
  - Problem
  - Try
- `Recommended actions`
  - gợi ý hành động cải thiện
- `Review draft`
  - nháp feedback để manager chỉnh và xác nhận
- `Evidence links`
  - PR/comment/thread/page tiêu biểu để làm căn cứ

### Output Không Còn Là Trọng Tâm Ở Phase Đầu
- project-developer match score
- top 3 team configurations
- WFU_effective factors cho planning board
- staffing recommendation cho allocation

---

## 7. In Scope Và Out of Scope

| Nhóm | In Scope cho Pillar 2 phase đầu | Out of Scope ở phase đầu |
|------|----------------------------------|---------------------------|
| Data | Team-scoped predefined GitHub, Slack optional, Confluence optional, time range | Department-wide scanning mặc định, full org-wide historical intelligence nếu data chưa sạch |
| Analysis | Signals, patterns, strengths, concerns, KPT, recommendations | Full 5-layer profile sâu như bản nghiên cứu gốc |
| Review | AI draft + human confirmation | Tự động hóa đánh giá cuối cùng |
| KPI | Performance signals, growth indicators | KPI engine chính thức, scoring cứng |
| Staffing | Có thể để future note | Match score, team recommendation, allocation optimization |
| HR decision | Không làm ở MVP | Promotion, retention, compensation decision support |

---

## 8. Những Thay Đổi Cần Hiểu Rõ So Với Spec/Proposal Hiện Tại

## 8.1 Thay Đổi Về Flow Chức Năng

### Trước
- gắn chặt với project flow
- output đổ sang planning board
- phục vụ phân người cho dự án

### Sau
- chạy độc lập như một feedback/review module
- không phụ thuộc Pillar 1
- không cần chờ Pillar 3/4
- tận dụng `Predefined Source Scope` đã có sẵn
- mặc định đi từ `team-scoped candidate graph`
- phục vụ insight và coaching trước tiên

## 8.2 Thay Đổi Về Input

### Trước
- GitHub + Slack + project requirements vector

### Sau
- team scope + predefined source scope + GitHub + Slack optional + Confluence optional + review context

## 8.3 Thay Đổi Về Output

### Trước
- developer profiles
- match score
- team recommendation
- WFU enhancement

### Sau
- insight report
- KPT draft
- recommendations
- human-confirmed review

---

## 9. Tech Stack Áp Dụng Riêng Cho Pillar 2 Phase Đầu

Phần này chỉ chọn các stack/tech thực sự cần từ danh sách stack tổng hợp trong `architecture-overview.md`.

## 9.1 Nhóm Bắt Buộc Cho MVP

| Concern | Tech | Vai trò trong Pillar 2 độc lập |
|---------|------|--------------------------------|
| UI Framework | `Next.js 15 App Router` | Xây giao diện chọn phạm vi phân tích, xem report, confirm draft |
| UI Core | `React 19` | Dựng các component report, evidence panel, review editor |
| Styling | `Tailwind CSS v4` | Dựng UI nhanh cho dashboard/report screen |
| API | `FastAPI` | Cung cấp endpoint cho collect/analyze/report/confirm |
| Schema validation | `Pydantic v2` | Validate request/response và schema insight |
| ORM | `SQLAlchemy 2.x` | Lưu report draft, confirmed review, metadata |
| Database | `PostgreSQL` | Lưu dữ liệu người dùng, run history, review outputs |
| Migrations | `Alembic` | Quản lý schema database |
| AI | `Claude API (Anthropic)` | Phân tích pattern, sinh insight/KPT/recommendations |
| Data pipeline | `GitHub CLI` / `GitHub API` | Thu thập commit/PR/review/issue signals |
| Data pipeline | `Slack API` hoặc Slack MCP | Thu thập collaboration signals nếu available |
| Data pipeline | `Confluence MCP` | Thu thập authorship/edit signals nếu available |
| API contract | `OpenAPI` | Đồng bộ contract FE/BE cho report schema |

## 9.2 Nhóm Nên Có Để Phát Triển Ổn Định

| Concern | Tech | Vai trò |
|---------|------|---------|
| Package manager FE | `pnpm 10` | Quản lý dependency frontend |
| Package manager BE | `uv` | Quản lý dependency backend |
| Formatter FE | `Oxfmt` | Format code frontend |
| Linter FE | `Oxlint` + `ESLint` | Kiểm tra code frontend |
| Formatter/Linter BE | `Ruff` | Format + lint backend |
| Type checking BE | `Mypy strict` | Giảm lỗi logic trong pipeline và AI output mapping |
| Testing FE | `Vitest` + `Testing Library` | Test UI report/confirm flow |
| Testing BE | `Pytest` + `httpx` | Test API và service layer |
| Git hooks | `simple-git-hooks` + `lint-staged` | Tự động check trước commit |
| Commit convention | `Conventional Commits` + `commitlint` | Giữ lịch sử commit rõ ràng |

## 9.3 Nhóm Chưa Cần Cho Phase Đầu

| Tech / Concept | Lý do chưa cần |
|----------------|----------------|
| `React DnD` | Chỉ cần khi có planning board kéo-thả |
| `Recharts / custom SVG` phức tạp | Có thể chưa cần nếu MVP chủ yếu là report và summary |
| `COCOMO II` | Thuộc estimation cho Pillar 1 / 3 |
| `Genetic Algorithm` | Thuộc optimization của planning board |
| `CPM` | Thuộc dependency planning và scheduling |
| `Earned Value / P(on_time)` | Thuộc execution monitoring của Pillar 4 |
| `WFU engine` | Chỉ cần khi gắn với allocation/planning |

---

## 10. Màn Hình Gợi Ý Cho MVP

Để dễ triển khai độc lập, có thể giới hạn UI của Pillar 2 phase đầu thành 4 màn:

1. `Scope Selection Screen`
- chọn team/developer
- hiển thị `Predefined Source Scope`
- chọn review context

2. `Data Summary Screen`
- xem dữ liệu đã collect được
- hiển thị data source status
- báo graceful skip nếu Slack/Confluence không có

3. `Insight Report Screen`
- strengths
- concerns
- recurring patterns
- KPT draft
- recommendations
- evidence links

4. `Review Confirmation Screen`
- manager edit draft
- confirm/finalize
- export hoặc lưu lại

---

## 11. Thông Điệp Trình Bày Nên Dùng

### One-liner Tiếng Việt

`Pillar 2` độc lập không tự động chấm KPI, mà giúp người quản lý review tốt hơn bằng cách thu thập tín hiệu làm việc từ các nguồn đã được định nghĩa sẵn, tổng hợp insight, và gợi ý hành động cải thiện có căn cứ dữ liệu.

### One-liner Tiếng Anh

`Pillar 2 as a standalone MVP does not automate KPI judgment; it helps managers review better by collecting work signals from predefined sources, summarizing insights, and recommending improvement actions with human confirmation.`

---

## 12. Kết Luận

Khi tách riêng để làm MVP, `Pillar 2` nên được hiểu là:
- một `feedback and review support system`,
- không phải một `full HR analytics platform`,
- không phải một `staffing optimizer`,
- và cũng chưa phải một `KPI automation engine`.

Việc thu hẹp như vậy giúp:
- scope gọn hơn,
- demo dễ hiểu hơn,
- giảm rủi ro nghiệp vụ,
- và vẫn giữ được giá trị rất rõ cho người dùng.
