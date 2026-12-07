---
title: 시나리오 속도 향상
description: 작업자 풀, 시나리오 설정 및 시나리오 디자인이 시나리오 실행 속도에 영향을 주는 방법과 시나리오 실행 속도를 높이고 속도를 낮추거나 제어하는 방법에 대해 알아봅니다.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# 시나리오 속도 향상

시나리오는 작업자 풀을 공유합니다. 이 문서의 각 설정 또는 패턴은 시나리오를 가장 빠른 항목에서 가장 많이 제어되는 항목으로 한 행을 따라 이동합니다. 속도는 한 시나리오가 한 번에 사용할 수 있는 작업자 수와 각 실행이 1을 보유하는 기간에서 나옵니다.

![병렬 작업자에서 예약된 배치로 20개의 메시지를 처리하는 5가지 방법](assets/speed-options-overview.gif)

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront 패키지</td>
   <td>
   <p>모든 Adobe Workfront 워크플로 패키지 및 모든 Adobe Workfront 자동화 및 통합 패키지</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Prime 및 Select 패키지 및 Workfront Fusion 추가 구매.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront 라이선스</td>
   <td>
   <p>표준</p>
   <p>작업 이상</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">제품</td>
   <td>
   <p>조직에 Workfront 자동화 및 통합이 포함되지 않은 Select 또는 Prime Workfront 패키지가 있는 경우 Adobe Workfront Fusion을 구매해야 합니다.</p>
   </td>
  </tr>
 </tbody>
</table>

이 테이블의 정보에 대한 자세한 내용은 [설명서의 액세스 요구 사항](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 시나리오가 작업자를 공유하는 방법

시나리오가 작업자 풀에 할당되고 해당 웹후크가 메시지를 풀의 한 큐에 넣습니다. 풀장에는 수십 명의 작업자가 근무하고 있으며, 모든 자유 작업자는 다음 메시지를 바로 받아들인다. 메시지는 동시에 실행되므로 큐를 가장 빨리 비울 수 있습니다.

![무료 근로자가 다음 메시지를 받는 동안 3개의 시나리오가 하나의 공유 대기열에 메시지를 넣습니다](assets/speed-shared-queue-and-workers.gif)

작업자 풀에 대한 자세한 내용은 [작업자 풀](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md)을 참조하십시오.

## 더 빨리 가는 방법

다음과 같은 방법으로 시나리오 속도를 높일 수 있습니다.

* **병렬 작업자 사용:** [시나리오가 작업자를 공유하는 방법](#how-scenarios-share-workers)에 설명된 일반적인 흐름입니다. 모든 자유 노동자들은 다음 메시지를 받아들인다.
* **순차적 처리 해제:** 시나리오에서는 사용 가능한 작업자의 수만큼 사용할 수 있습니다. 자세한 내용은 [순차적 처리](#sequential-processing)를 참조하십시오.
* **더 큰 일괄 처리:** 호출 또는 실행당 더 많은 메시지를 처리합니다. 자세한 내용은 [일정에 따라 일괄 처리](#batch-on-a-schedule)를 참조하십시오.
* **절전 모드 제거 또는 단축:** 모든 절전 모드에는 작업자가 아무 작업도 하지 않습니다. 자세한 내용은 [절전 모드](#sleeps)를 참조하십시오.

시나리오 설정을 변경하는 방법에 대한 자세한 내용은 [시나리오 설정 구성](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)을 참조하십시오.

### 일정에 따른 일괄 처리

API에서 5의 벌크로 된 파일을 승인하면 1분마다 예약된 시나리오가 실행당 5개의 파일을 가져옵니다. 처리량은 간격당 배치 크기이지만 파일이 큽니다.

![시나리오는 매 분마다 실행되며 실행당 5개의 파일을 가져옵니다](assets/speed-scheduled-batching.gif)

예약에 대한 자세한 내용은 [시나리오 예약](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)을 참조하세요.

## 시나리오를 느리게 하거나 제어하는 방법

### 순차적 처리

일반적으로 자유 근로자들은 메시지를 병렬로 받아들입니다. Webhook 기반 시나리오는 대신 순차적으로 실행될 수 있습니다. [!UICONTROL 순차적 처리]가 켜진 상태에서는 시나리오가 최대 한 명의 작업자를 예약하므로 많은 작업자가 비어 있는 경우에도 한 번에 한 메시지씩 순서대로 작동합니다. 대기열에 추가된 1,000개의 메시지로 마지막 메시지는 앞에 있는 999를 기다립니다.

![순차적인 처리를 표시하기 위해 1,000개의 점이 하나씩 채워집니다](assets/speed-sequential-processing.gif)

설정에 대한 자세한 내용은 시나리오 설정 구성 문서에서 [순차적 처리](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing)를 참조하십시오.

### 순차적 일괄 처리

병렬 Webhook 시나리오는 대상 시스템에 대해 너무 빠를 수 있으며 순차적 시나리오는 너무 느릴 수 있습니다. [!UICONTROL 순차적 처리]를 사용하도록 설정하되, [!UICONTROL 최대 주기 수]를 설정하여 각 실행을 큐에서 일괄 처리할 수 있도록 설정하십시오. 시나리오는 여전히 한 명의 작업자를 예약하고 한 번에 한 번의 호출을 수행하며 배치 크기는 속도를 설정합니다. 타겟 시스템에는 한 번에 두 개 이상의 호출이 표시되지 않습니다.

다음 예에서 20개의 메시지를 한 번에 4개의 호출로 동시에 처리하는 경우 10초, 5의 순차적 일괄 처리로 처리하는 경우 16초, 순차적으로 처리하는 경우 40초가 소요됩니다.

![20개의 메시지를 동시에, 한 번에 하나씩, 5개의 순차적 묶음으로 처리했습니다](assets/speed-sequential-batching.gif)

설정에 대한 자세한 내용은 시나리오 설정 구성 문서에서 [최대 주기 수](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles)를 참조하십시오.

### 예약된 실행

예약된 실행은 겹치지 않습니다. 다음 틱 마크가 도착할 때 실행이 계속 진행 중인 경우 해당 틱 마크는 생략됩니다. 현재 실행이 완료될 때까지 새 실행이 시작되지 않고 다음 실행이 다음 확인 시 시작됩니다. 장시간은 1회 1회 운행합니다.

![장기 실행이 실행되는 동안 일정 확인 표시가 보류됩니다](assets/speed-scheduled-runs.gif)

예약에 대한 자세한 내용은 [시나리오 예약](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)을 참조하세요.

### 데이터 저장소의 공정한 큐

DAM과 같은 타겟 시스템에서 한 번에 한 번의 쓰기를 허용하면 쓰기 순서가 속도를 제어하는 유일한 방법입니다. 먼저 첫 번째, 첫 번째 아웃은 먼저 도착한 대형 프로젝트의 모든 자산 뒤에 작은 프로젝트를 대기시킵니다. 공정한 질서로 두 프로젝트가 교대로 돌아가게 된다.

다음 예에서 프로젝트 A에는 1,000개의 자산이 있고 프로젝트 B에는 10개의 자산이 있으며 쓰기당 10초입니다. 선입선출 시 프로젝트 B는 약 2.8시간 대기합니다. 공정한 주문으로 프로젝트 B는 3분 20초 동안 대기하며 프로젝트 A는 100초 동안 지연됩니다.

![두 개의 막대가 DAM 쓰기 순서를 표시하며 우선 공정한 순서와 비교됩니다](assets/speed-fair-order.gif)

공정한 질서를 만들려면 작업을 데이터 저장소에 넣고 한 순차적 시나리오가 매번 순위가 가장 낮은 항목을 작성하도록 합니다.

![접수 시나리오가 정렬된 데이터 저장소를 채우고 Dispatcher가 최저 등급을 DAM에 기록합니다](assets/speed-fair-queue-pattern.gif)

이 패턴은 다음 두 가지 시나리오를 사용합니다.

* **접수 시나리오:** 웹후크로 시작하는 빠른 순차적 시나리오입니다. 에셋당 하나의 레코드를 데이터 저장소에 기록합니다. DAM 호출이 없고 절전 모드가 없습니다.
* **Dispatcher 시나리오:** 예약되고 순차적 시나리오이며 DAM에 쓰는 유일한 시나리오입니다. 각 사이클에서 순위 및 도착별로 정렬된 보류 레코드를 1로 제한하여 검색합니다. 진행 중인 레코드를 표시하고, 쓰고, 완료로 표시합니다.

라운드는 Dispatcher가 마지막으로 수행한 레코드의 순위입니다. 새 프로젝트는 현재 라운드에서 시작되므로 전체 라인을 점프하거나 뒤로 이동하는 대신 회전을 결합합니다. 다음 공식을 사용하여 각 레코드의 등급을 계산합니다.

`rank = max(round, project's last rank) + 1`

데이터 저장소를 만드는 방법에 대한 자세한 내용은 [데이터 저장소 만들기 및 관리](/help/workfront-fusion/create-scenarios/map-data/data-stores.md)를 참조하십시오. 데이터 저장소에서 레코드를 추가, 검색 및 업데이트하는 방법에 대한 자세한 내용은 [데이터 저장소 모듈](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md)을 참조하십시오. Dispatcher 시나리오를 예약하는 방법에 대한 자세한 내용은 [시나리오 예약](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)을 참조하십시오.

### 절전 모드

최후의 수단으로만 잠을 자라. 수면은 모든 메시지에 대해 지불되며, 노동자가 아무 것도 하지 못하도록 합니다.

순차적 시나리오에서는 작업자가 한 명뿐이므로 모든 일시 중지가 전체 대기열을 지연시킵니다. 다음 예에서는 각 메시지에 2초 간의 작업이 소요되고 한 번의 수면은 3초를 더합니다. 직원 1명이 사용하는 경우 1,000개의 메시지는 수면 없이 33분, 수면 상태로 83분이 소요됩니다.

![절전 모드 모듈 사용 및 사용 안 함 순차적 시나리오](assets/speed-sleeps-sequential.gif)

순차적인 처리가 없으면 다른 작업자들은 계속 일을 합니다. 동일한 4명의 작업자를 사용할 경우 큐가 2.5배 느리게 지워지며 8분 20초가 아닌 20분 50초가 소요됩니다. 각각의 수면 중인 작업자는 또한 수영장의 모든 다른 시나리오에서는 사용할 수 없습니다.

![절전 모드 모듈 유무와 함께 여러 작업자를 사용하는 시나리오](assets/speed-sleeps-not-sequential.gif)

Sleep 모듈에 대한 자세한 내용은 문서 도구 모듈에서 [Sleep](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep)을(를) 참조하십시오.

## 작업을 분할하거나 다른 시나리오를 호출하는 방법

### HTTP로 하위 시나리오 호출

상위 시나리오에서는 [!UICONTROL HTTP] 모듈로 하위 시나리오를 호출할 수 있습니다. 하위 시나리오는 사용자 지정 웹후크로 시작합니다. 상위 대기 여부는 하위 항목이 [!UICONTROL Webhook 응답] 모듈로 끝나는지 여부에 따라 달라집니다.

* **하위 항목에 Webhook 응답 모듈이 없습니다.** Webhook 응답이 한 번에 `200 Accepted`입니다. 상위 시나리오는 결과 없이 계속되지만 하위 시나리오는 자체 실행됩니다.
* **하위 모듈이 Webhook 응답 모듈로 끝납니다.** 상위 [!UICONTROL HTTP] 모듈이 대기하고 하위 모듈의 결과를 가져옵니다. 상위 항목이 최대 5분 동안 대기합니다. 그 후에는 일반적으로 무료인 작업자가 없으므로 `200 Accepted`이(가) 발생하고 결과가 없습니다.

대기 시간은 하위 큐 대기 시간과 하위 실행 시간이며 최대 5분입니다.

![상위 시나리오가 Webhook 응답 모듈이 있거나 없는 하위 시나리오를 호출합니다](assets/speed-http-to-child-webhook.gif)

사용자 지정 웹후크를 만들고 웹후크 응답 모듈을 추가하는 방법에 대한 자세한 내용은 [웹후크](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md)를 참조하십시오. HTTP 모듈을 구성하는 방법에 대한 자세한 내용은 [HTTP 모듈](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)을 참조하십시오. 5분 Webhook 응답 시간 제한에 대한 자세한 내용은 [Fusion 성능 보호](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks)를 참조하십시오.

### 체인: 대기 또는 화재 및 포기

[!UICONTROL 체인] 커넥터가 하위 시나리오를 호출합니다. 기본적으로 상위 시나리오는 대기하고 하위 항목의 출력을 가져오며 대기 시간은 상위 항목의 40분 시간 제한에 포함되지 않습니다. [!UICONTROL 실행 및 삭제]를 사용하면 부모는 한 번에 계속되지만 자녀가 실행, 성공 또는 실패했는지 여부를 알 수 없습니다. [!UICONTROL 실행 및 삭제]은(는) 기본적으로 꺼져 있습니다.

하위 시나리오는 모든 경로에서 [!UICONTROL 부모에게 반환] 모듈에 도달해야 합니다. 그렇지 않으면 부모는 영원히 기다립니다.

다음 예에서 상위 실행은 하위 항목을 기다린 후 출력을 반환할 때 30초가 소요되며, [!UICONTROL 실행 및 삭제]를 수행하고 출력이 없는 경우 10초가 걸립니다.

![하위 시나리오를 기다리는 상위 시나리오와 실행 및 포기 비교](assets/speed-chain-connector.gif)

체인 시나리오가 작동하는 방식에 대한 자세한 내용은 [여러 시나리오를 함께 연결](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md)을 참조하십시오. 체인 모듈을 구성하는 방법에 대한 자세한 내용은 [체인 모듈](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)을 참조하십시오. 시나리오 시간 초과에 대한 자세한 내용은 [Fusion 성능 보호](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios)를 참조하십시오.

### 반복자 및 집계

반복기는 배열을 별도의 번들로 전환합니다. 이후 모듈은 동일한 작업자에서 동일한 실행에서 번들마다 하나씩 실행됩니다. 취합자는 번들을 다시 하나로 취합하므로 8개의 호출은 1개의 대량 호출 또는 1개의 파일이 됩니다.

다음 예에서 항목 8개는 항목당 호출 시 16초, 일괄 호출 시 5초가 소요됩니다.

![항목당 호출과 집계 및 대량 호출로 처리된 항목 8개](assets/speed-iterator-and-aggregator.gif)

자세한 내용은 [반복자 모듈](/help/workfront-fusion/references/modules/iterator-module.md) 및 [집계 모듈](/help/workfront-fusion/references/modules/aggregator-module.md)을 참조하십시오.

### 하위 시나리오로 팬아웃

반복자만 한 번에 하나씩 항목을 처리합니다. 대신 [!UICONTROL 체인]이(가) [!UICONTROL 실행 및 삭제]&#x200B;(으)로 설정되거나 Webhook에 대한 HTTP 호출을 사용하여 각 항목을 하위 시나리오로 보냅니다. 그리고 자유 노동자들은 아이들을 병렬로 운영한다. 각 하위 항목을 기다리면 프로세스가 다시 순차적이 됩니다.

다음 예에서는 20개 항목이 각각 10초 정도 걸립니다. 한 번의 실행에서 반복기는 3분 20초가 소요됩니다. 4명의 무료 근로자가 51초 동안 화재 및 잊기. 각 아이를 기다리는 데 3분 25초가 소요됩니다.

![반복자가 한 번에 처리한 항목 중 &lbrace;20개가 하위 시나리오로 확장되어 각 하위 항목을 기다리는 중](assets/speed-fan-out.gif)

체인 및 HTTP 모듈을 구성하는 방법에 대한 자세한 내용은 [체인 모듈](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) 및 [HTTP 모듈](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)을 참조하십시오.

### Webhook 우선 순위

풀의 모든 시나리오가 하나의 큐를 공유합니다. 많은 자동차 회사들이 직원들을 경쟁할 때, 중요한 메시지는 다른 회사들 뒤에 남겨질 수 있다. 웹후크에 더 높은 우선 순위를 부여하고 자유 근로자들이 먼저 메시지를 받아들입니다. 진행 중인 실행은 중단되지 않습니다. [!UICONTROL Webhooks] 페이지의 [!UICONTROL 우선 순위] 열에서 우선 순위를 설정했습니다. 팀 관리자, 조직 관리자 및 조직 소유자는 이를 변경할 수 있습니다.

다음 예에서는 작업자 한 명이 무료이고 웹후크 B의 중요한 메시지가 도착할 때 웹후크 A의 메시지 6개가 대기열에 있습니다. 각 메시지는 4초 정도 소요됩니다. 우선 순위가 같은 B는 23초를 기다립니다. 우선 순위가 높은 경우 B는 3초를 기다립니다.

![한 작업자가 우선순위가 같고 우선순위가 높은 두 개의 웹후크에서 메시지를 가져옵니다](assets/speed-webhook-priority.gif)

웹후크의 우선 순위를 설정하는 방법에 대한 자세한 내용은 웹후크 편집 문서에서 [웹후크의 우선 순위 설정](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority)을 참조하십시오.

## 속도를 설정하는 항목 요약

| 접근 방식 | 기능 | 속도 |
| --- | --- | --- |
| 병렬 작업 | 시나리오는 작업자 풀과 하나의 큐를 공유하며 모든 무료 작업자가 다음 메시지를 가져옵니다. 수면은 작업자를 바쁘게 만들기 때문에 메시지당 시간으로 계산됩니다. | 초당 메시지 ≈ 자유 작업자 ÷ 메시지당 시간 |
| 순차적 처리 | 메시지는 최대 한 명의 작업자를 예약하므로 한 번에 하나씩 순서대로 실행됩니다. | 초당 메시지 수 = 1 ÷(작업 + 절전 모드) |
| 순차적 일괄 처리 | 한 번에 한 명의 작업자와 한 번의 호출을 유지하지만 실행당 일괄 처리를 수행합니다. | 초당 메시지 = 실행당 일괄 처리 크기 ÷ 시간 |
| 일괄 처리된 일정 | 그 더미는 어떤 크기라도 될 수 있다. 속도는 한 번의 실행에 걸리는 항목 수와 시작 빈도로 설정됩니다. | 분당 항목 = 배치 크기 ÷ 간격 |
| 예약된 실행 | 실행은 겹치지 않습니다. 실행 중에 도착하는 틱 마크는 건너뜁니다. | 한 번에 한 번만 실행 |
| 단일 스레드 대상 | 명령만이 유일한 수단이다. 데이터 저장소와 하나의 순차적 디스패처가 가장 낮은 등급을 먼저 사용합니다. | rank = max(round, 프로젝트의 마지막 순위) + 1 |
| 하위 웹후크에 대한 HTTP | 상위 항목은 하위 항목에 Webhook 응답 모듈이 있는 경우에만 최대 5분 동안 하위 항목의 응답을 기다립니다. | 상위 대기 = 하위 큐 대기 + 하위 실행 시간, 최대 5분 |
| 체인 | Waiting은 하위 항목의 출력을 반환합니다. Fire and Forget은 부모를 한 번에 자유롭게 하지만 자녀의 결과를 숨깁니다. | 상위 실행 = 자체 작업 + 하위 실행(대기) 또는 자체 작업(실행 및 무시) |
| 반복자 및 집계 | 반복기는 항목당 한 번씩 다음 모듈을 실행합니다. 집계자는 많은 번들을 하나의 호출 또는 파일로 변환합니다. | 호출 = 항목(반복자) 또는 1(누적 사용) |
| 팬 아웃 | 기다리지 않고 각 항목을 하위 시나리오에 전달합니다. | 시간 ≈ 항목 × 항목당 시간 ÷ 자유 작업자 |
| Webhook 우선 순위 | 우선 순위가 높은 웹 후크가 먼저 처리됩니다. | 높은 우선 순위, 우선 순위 |
| 절전 모드 | 모든 메시지에 대해 돈을 지불했고, 노동자는 아무것도 하지 않는다. | 메시지당 시간 = 작업 + 절전 모드 |
