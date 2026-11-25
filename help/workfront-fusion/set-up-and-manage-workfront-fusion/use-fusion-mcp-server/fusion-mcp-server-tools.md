---
title: Adobe Workfront Fusion MCP 서버 도구
description: Adobe Workfront Fusion MCP 서버가 AI 에이전트 플랫폼 및 Coworker에 노출하는 도구의 참조 목록
source-git-commit: daed5498e4830c7eb66e295081dfd486d3ef610b
workflow-type: tm+mt
source-wordcount: '1632'
ht-degree: 7%
---

# Adobe Workfront Fusion MCP 서버 도구


이 문서에서는 Adobe Workfront Fusion MCP 서버가 연결된 AI 에이전트에 노출하는 도구를 나열합니다. Fusion 항목을 검색, 검사, 생성, 실행, 업데이트 또는 삭제하도록 요청하면 에이전트가 사용자를 대신하여 이러한 도구를 호출합니다.

Claude, ChatGPT, Copilot 또는 자체 에이전트의 사용자 정의 MCP 연결 및 독립 실행형 및 Fusion 오른쪽 레일의 Coworker와 같은 도구를 모든 지원되는 표면에서 사용할 수 있습니다. 설정에 대해서는 [Adobe Workfront Fusion MCP 서버 구성](configure-fusion-mcp-server.md)을 참조하십시오.

에이전트는 Adobe ID, Fusion 조직 역할 및 팀 역할을 사용하여 Fusion에서 작동합니다. 도구는 Fusion에서 해당 권한이 있는 경우에만 작동합니다. Adobe은 에이전트가 Fusion 데이터에 적용한 변경에 대해 책임을 지지 않습니다.

## 읽기 및 쓰기 작업

각 도구는 다음과 같이 분류됩니다.

* **읽기**: 시나리오 나열 또는 실행 가져오기와 같이 아무 것도 변경하지 않고 정보를 검색합니다.
* **쓰기**: 시나리오를 복제하거나 웹후크 큐를 지우는 것과 같은 Fusion 데이터를 만들거나, 변경하거나, 실행하거나, 삭제합니다.

조직 소유자 및 관리자는 전체 조직에 대해 읽기 전용 도구 및 쓰기 도구를 허용하거나 비활성화할 수 있습니다. 비활성화된 도구는 도구 목록에 표시되지 않으며, 에이전트에서 해당 도구를 호출하면 Fusion에서 거부합니다. 이 설정은 공식 Fusion MCP 서버를 통해 수행되는 도구 호출만 제한합니다. 사용자가 Fusion 사용자 인터페이스, API 또는 다른 통합을 통해 수행하는 작업은 여전히 Fusion에서 각 사용자의 권한에 의해 제어됩니다. 자세한 내용은 [조직의 MCP 환경 설정 관리](/help/workfront-fusion/set-up-and-manage-workfront-fusion/use-fusion-mcp-server/configure-fusion-mcp-server.md#manage-mcp-preferences-for-your-organization)를 참조하십시오.

## 조직 도구

활성 조직은 현재 세션의 다른 모든 도구에 적용됩니다.

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 조직 나열 | `fusion_orgs_list` | 읽기 | ID, 지역(영역) 및 레이블을 사용하여 액세스할 수 있는 Fusion 조직을 나열합니다. |
| 활성 조직 설정 | `fusion_orgs_set` | Session | 현재 세션에 대한 활성 조직을 전환합니다. Fusion 데이터는 변경되지 않습니다. |
| 현재 조직 가져오기 | `fusion_organizations_get` | 읽기 | 현재 조직을 반환합니다. |
| 조직 나열 | `fusion_organizations_list` | 읽기 | 볼 수 있는 모든 조직을 나열합니다. |

## 팀

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 팀 나열 | `fusion_teams_list` | 읽기 | 볼 수 있는 조직의 팀을 나열합니다. |
| 팀 가져오기 | `fusion_teams_get` | 읽기 | 조직의 단일 팀을 반환합니다. |
| 팀 삭제 | `fusion_teams_delete` | 쓰기 | 팀을 삭제합니다. 또한 시나리오를 중지하고 권한을 제거합니다. API를 통해 실행 취소할 수 없으며 확인이 필요합니다. |

## 사용자

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| Fusion 영역 가져오기 | `fusion_users_get_regions` | 읽기 | 액세스할 수 있는 Fusion 지역 및 조직을 반환합니다. 유효한 조직 ID를 찾는 데 사용합니다. |
| 현재 사용자 가져오기 | `fusion_users_get_me` | 읽기 | 조직 및 팀 역할과 함께 프로필을 반환합니다. |
| 사용자 나열 | `fusion_users_list` | 읽기 | 조직의 사용자를 나열합니다. |
| 사용자 가져오기 | `fusion_users_get` | 읽기 | 조직의 단일 사용자를 반환합니다. |

## 시나리오 도구

### 시나리오

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 시나리오 나열 | `fusion_scenarios_list` | 읽기 | 조직의 시나리오를 나열합니다. |
| 시나리오 가져오기 | `fusion_scenarios_get` | 읽기 | 전체 블루프린트가 포함된 시나리오를 반환합니다. |
| 시나리오 링크 가져오기 | `fusion_scenarios_get_link` | 읽기 | 브라우저에서 시나리오를 열려면 Fusion UI 링크를 반환합니다. |
| 시나리오 종속성 가져오기 | `fusion_scenarios_getDependencies` | 읽기 | 시나리오의 블루프린트 참조에 대한 연결, 키, 데이터 저장소, 데이터 구조 및 웹후크를 반환합니다. |
| 종속 시나리오 찾기 | `fusion_scenarios_dependents` | 읽기 | 주어진 웹후크, 데이터 저장소, 데이터 구조, 연결, 키 또는 시나리오를 참조하는 시나리오를 찾습니다. 리소스를 변경하거나 삭제하기 전에 영향 분석에 유용합니다. |
| 블루프린트 유효성 검사 | `fusion_scenarios_validate_blueprint` | 읽기 | 아무것도 저장하지 않고 팀(모듈 참조, 연결, 필수 필드)에 대해 블루프린트의 구조를 확인합니다. |
| 시나리오 만들기 | `fusion_scenarios_create` | 쓰기 | 블루프린트에서 이름, 설명, 폴더, 예약 및 순차적 처리 옵션을 사용하여 팀에 시나리오를 만듭니다. |
| 복제 시나리오 | `fusion_scenarios_clone` | 쓰기 | 시나리오를 동일한 팀 또는 다른 팀으로 복제합니다. 팀 간에 복제할 때는 각 연결, 웹후크, 데이터 저장소, 데이터 구조 및 키를 대상 리소스에 매핑합니다. 선택적으로 마지막 처리된 레코드에서 계속합니다. |
| 시나리오 업데이트 | `fusion_scenarios_update` | 쓰기 | 이름, 설명, 폴더, 예약 또는 활성 상태(활성화/비활성화)를 변경합니다. 또한 삭제된 시나리오를 복원할 수 있습니다. |
| 시나리오 한 번 실행 | `fusion_scenarios_execute` | 쓰기 | 시나리오를 한 번 실행하고 결과를 기다린 후(최대 시간 초과) 상태 및 오류 메시지를 반환합니다. 즉각적인(웹후크에서 트리거되는) 시나리오에서는 지원되지 않습니다. |
| 시나리오 삭제 | `fusion_scenarios_delete` | 쓰기 | 시나리오를 삭제합니다. 삭제된 시나리오는 **시나리오 업데이트**(으)로 복원할 수 있습니다. |

프롬프트 예:

* _마케팅 팀에서 6개월 동안 편집하지 않은 활성 시나리오는 무엇입니까?_
* _Salesforce → Workfront 동기화 시나리오에서는 어떤 연결을 사용합니까?_
* _영업팀에 &quot;잠재 고객 접수&quot;를 복제하고 영업 Salesforce 연결에서 바꿉니다._
* _가져오기 전에 이 블루프린트의 유효성을 검사하십시오._
* _&quot;야간 보고서&quot;를 한 번 실행하고 성공 여부를 알려 주십시오._

### 시나리오 버전

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 시나리오 버전 나열 | `fusion_scenario_versions_list` | 읽기 | 시나리오의 저장된 버전을 나열합니다. `version`, `createdAt`, `comment` 기준으로 필터링합니다. |
| 시나리오 버전 가져오기 | `fusion_scenario_versions_get` | 읽기 | 특정 버전에 대한 블루프린트 및 메타데이터를 반환합니다. |
| 시나리오 버전 만들기 | `fusion_scenario_versions_create` | 쓰기 | 블루프린트를 새 시나리오 버전으로 게시하면 라이브 블루프린트가 됩니다. 이전 버전은 유지되며 동일한 블루프린트를 게시해도 아무 작업도 수행되지 않습니다. |

프롬프트 예:

* _이 시나리오의 버전 12와 버전 14 사이에 변경된 사항은 무엇입니까?_

### 폴더

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 목록 폴더 | `fusion_folders_list` | 읽기 | 시나리오 카운트와 함께 시나리오 폴더를 나열합니다. |
| 폴더 만들기 | `fusion_folders_create` | 쓰기 | 팀에 폴더를 만듭니다. |
| 폴더 이름 바꾸기 | `fusion_folders_update` | 쓰기 | 폴더 이름을 바꿉니다. |
| 폴더 삭제 | `fusion_folders_delete` | 쓰기 | 폴더를 삭제합니다. |

## 실행 도구

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 실행 나열 | `fusion_executions_list` | 읽기 | 시나리오 또는 불완전한 실행에 대한 실행을 나열합니다. `status`(예: 오류의 경우 `status==3`, 경고의 경우 `status==2`), `timestamp`, `duration`, `bundles`, `operations`, `transfer` 기준으로 필터링합니다. 선택적으로 체크 실행을 포함합니다. |
| 실행 가져오기 | `fusion_executions_get` | 읽기 | 시나리오 또는 불완전한 실행에 대한 단일 실행 및 메타데이터를 반환합니다. |

프롬프트 예:

* _어제 &quot;송장 동기화&quot;를 실행하지 못한 항목을 표시하고 오류를 요약합니다._
* _이번 주에 가장 많은 작업을 사용한 시나리오는 무엇입니까?_

## 작업(사용) 도구

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 작업 가져오기 | `fusion_operations_get` | 읽기 | 최대 1년의 날짜 범위에 대한 작업 시계열(일 또는 개월별)을 반환합니다. 팀, 시나리오 또는 패키지로 필터링하고 모듈, 패키지, 시나리오 또는 팀으로 필터링합니다. |
| 작업 요약 가져오기 | `fusion_operations_summary_by_org` | 읽기 | 날짜 범위에 대한 시나리오 및 팀당 총 작업 수에 전체 합계를 반환합니다. |

프롬프트 예:

* _지난 달 작업별 상위 10개 시나리오._
* _Q3에 Salesforce 앱이 사용한 작업은 몇 개입니까?_

## 연결 및 주요 도구

이 도구는 메타데이터만 반환합니다. 자격 증명, 토큰 또는 비밀 값을 반환하지 않습니다.

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 연결 검색 | `fusion_connections_search` | 읽기 | 연결을 나열합니다. `name`, `accountName`, `accountType`, `expire`, `teamId`, `scopesCount`, `editable`, `environmentType`, `authenticationType` 기준으로 필터링합니다. |
| 연결 가져오기 | `fusion_connections_get` | 읽기 | 단일 연결에 대한 세부 사항을 반환합니다. |
| 연결 삭제 | `fusion_connections_delete` | 쓰기 | 연결을 삭제합니다. 웹후크가 여전히 종속되어 있는 경우 실패합니다. 이를 사용하는 시나리오는 삭제를 차단하지 않고 분리됩니다. |
| 키 검색 | `fusion_keys_search` | 읽기 | 키를 나열합니다. `name`, `typeName`, `teamId` 기준으로 필터링합니다. |
| 키 가져오기 | `fusion_keys_get` | 읽기 | 단일 키에 대한 세부 정보를 반환합니다. |
| 키 삭제 | `fusion_keys_delete` | 쓰기 | 키를 삭제합니다. 이를 사용하는 시나리오는 삭제를 차단하지 않습니다. |

프롬프트 예:

* _앞으로 30일 후에 만료되는 연결과 해당 연결을 사용하는 시나리오_

## Webhook 도구

### 웹후크

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 웹 후크 나열 | `fusion_hooks_list` | 읽기 | 웹후크(후크)를 나열합니다. `name`, `teamId`, `type`, `enabled`, `gone`, `typeName`, `scenarioId`, `priority`, `detached` 등을 기준으로 필터링합니다. |
| Webhook 가져오기 | `fusion_hooks_get` | 읽기 | 웹후크의 구성, 소유자 바인딩 및 외부 참조를 반환합니다. |
| 웹후크 종속성 가져오기 | `fusion_hooks_dependencies` | 읽기 | 웹후크가 참조하는 연결, 데이터 구조 및 키를 나열합니다. 복제하기 전에 실행하십시오. |
| Webhook 복제 | `fusion_hooks_clone` | 쓰기 | 웹 후크를 새 URL과 함께 복사합니다. 원할 경우 다른 팀에 복사합니다. 해당 연결, 데이터 구조 또는 키를 바꿀 수 있습니다. |
| Webhook 삭제 | `fusion_hooks_delete` | 쓰기 | 웹후크 및 대기 중인 이벤트를 삭제합니다. 웹후크 작성자만 삭제할 수 있습니다. |
| 종속 웹후크 찾기 | `fusion_hooks_dependents` | 읽기 | 주어진 연결을 참조하는 웹후크를 검색합니다. |

### Webhook 큐

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | -------- | --- |
| 큐 통계 가져오기 | `fusion_queue_stats` | 읽기 | 대기열에 추가된 이벤트 수, 대기열 제한 및 웹후크의 활성화 여부를 반환합니다. |
| 목록 큐 | `fusion_queue_list` | 읽기 | 처리 대기 중인 받은 웹후크 이벤트를 나열합니다. |
| 큐 항목 가져오기 | `fusion_queue_get` | 읽기 | 디코딩된 페이로드를 포함하여 큐에 있는 단일 이벤트를 반환합니다. |
| 대기열 항목 삭제 | `fusion_hook_queue_delete` | 쓰기 | 큐에 있는 웹후크 이벤트를 ID(최대 50개)별로 삭제하거나, 선택적 제외를 사용하여 모두 삭제합니다. 연결된 도구 이름이 `fusion_hook_queue_delete`이고 이전 `fusion_queue_delete` 이름과 일치하지 않습니다. |

프롬프트 예:

* _양식 제출물 웹후크를 백업하고 있습니까?_
* _가장 오래된 큐에 있는 이벤트의 페이로드를 표시합니다._

## 데이터 저장소 및 데이터 구조 도구

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 데이터 저장소 나열 | `fusion_datastores_list` | 읽기 | 레코드 수, 크기 및 최대 크기로 데이터 저장소를 나열합니다. |
| 데이터 저장소 가져오기 | `fusion_datastores_get` | 읽기 | 데이터 저장소의 메타데이터와 사용량, 연결된 데이터 구조 및 엄격한 유효성 검사 설정을 반환합니다. |
| 데이터 저장소 삭제 | `fusion_datastores_delete` | 쓰기 | 데이터 저장소 및 모든 해당 레코드를 삭제합니다. 시나리오가 여전히 이 변수를 사용하는 경우 실패합니다. |
| 데이터 저장소 레코드 나열 | `fusion_data_list` | 읽기 | 오프셋 페이징을 사용하여 데이터 저장소에서 레코드(키 + JSON 데이터)를 읽습니다. |
| 데이터 저장소 레코드 삭제 | `fusion_data_stores_data_delete` | 쓰기 | 키별로 여러 레코드를 삭제하거나 선택적 제외가 있는 모든 레코드를 삭제합니다. |
| 데이터 저장소 레코드 삭제 | `fusion_data_stores_data_key_delete` | 쓰기 | 키로 레코드를 하나씩 삭제합니다. 키가 없는 경우에도 성공합니다. |
| 종속 데이터 저장소 찾기 | `fusion_datastores_dependents` | 읽기 | 지정된 데이터 구조를 사용하는 데이터 저장소를 찾습니다. |
| 데이터 구조 검색 | `fusion_data_structures_search` | 읽기 | 데이터 구조를 나열합니다. `name`, `strict`, `teamId` 기준으로 필터링합니다. |
| 데이터 구조 가져오기 | `fusion_data_structures_get` | 읽기 | 전체 필드 사양을 포함한 데이터 구조를 반환합니다. |
| 데이터 구조 삭제 | `fusion_data_structures_delete` | 쓰기 | 데이터 구조를 삭제합니다. 데이터 저장소에서 여전히 를 사용하는 경우 실패합니다. |

프롬프트 예:

* _80% 이상 가득 찬 데이터 저장소는 무엇입니까?_
* _고객 맵 데이터 저장소에서 처음 20개의 레코드를 보여 줍니다._

## 활동 로그 도구

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 활동 로그 나열 | `fusion_activity_logs_list` | 읽기 | 조직에 대한 감사 이벤트(누가 어떤 작업을 수행했는지, 어떤 엔티티에 언제 수행했는지)를 나열합니다. `entity`(예: `scenario`, `connection`, `webhook`, `data store`, `user`), `action`(예: `created`, `deleted`, `updated`, `transferred ownership`), 사용자, 팀 및 타임스탬프로 필터링합니다. |
| 활동 로그 내보내기 | `fusion_activity_logs_export` | 읽기 | 동일한 필터를 사용하여 활동 로그를 CSV 또는 XLSX로 내보냅니다. |

프롬프트 예:

* _지난 7일 동안 시나리오를 삭제한 사용자는 누구입니까?_
* _이번 분기의 모든 연결 변경 내용을 Excel로 내보냅니다._

## 피드백

| 도구 | 이름 | 작업 | 설명 |
| --- | --- | --- | --- |
| 피드백 제출 | `fusion_feedback_submit` | 쓰기 | 피드백(버그, 잘못된 결과, 기능 요청, 칭찬 또는 기타)을 Fusion 팀에 보냅니다. |

## Coworker

이 문서의 모든 도구는 동일한 읽기/쓰기 설정 및 사용자의 권한에 따라 Coworker(독립 실행형 및 Fusion 오른쪽 레일)에서 모두 사용할 수 있습니다.

## 도구 업데이트 방법

Adobe이 새로운 버전의 Fusion MCP 서버를 출시하면 연결된 에이전트가 업데이트된 도구 세트를 자동으로 수거합니다. 다시 연결할 필요가 없습니다.


