---
title: 웹후크 편집
description: Workfront 및 Workfront Planning 커넥터에 대한 기존 웹후크를 편집할 수 있습니다.
author: Becky
feature: Workfront Fusion
exl-id: 86849d21-5a74-43f7-9ccf-dff4421cc981
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 3%
---
# 웹후크 편집

기존 웹후크를 편집할 수 있습니다. 이러한 웹후크를 사용하는 시나리오에서는 앞으로 새 구성을 사용하게 되므로 웹후크를 새로 만들어 영향을 받는 모든 시나리오에 수동으로 할당할 필요가 없습니다.

웹후크는 다음 커넥터에 대해서만 편집할 수 있습니다.

* Workfront
* Workfront Planning

>[!IMPORTANT]
>
>Webhook을 업데이트할 때에는 다음 사항을 고려하십시오.
>
>* 편집된 웹후크는 Workfront 이벤트 구독에서 새 구독으로 처리됩니다. 이전 웹후크 구성은 별도의 이벤트 구독으로 간주되므로 이벤트 구독 내역이 보존되지 않습니다.
>* 이전 이벤트 구독에서 새 이벤트 구독으로의 전환이 완벽하게 동기화되지 않을 수 있습니다. 따라서 이벤트를 두 번 받거나(새 구독이 이전 구독이 중지되기 전에 시작되는 경우) 이벤트를 놓칠 수 있습니다(새 구독이 시작되기 전에 이전 구독이 중지되는 경우).

## 웹후크 편집

시나리오 또는 웹후크 목록에서 웹후크를 편집할 수 있습니다.

### 시나리오에서 웹후크 편집

>[!NOTE]
>
>이 기능은 Workfront 또는 Workfront Planning 인스턴트 트리거 모듈이 있는 시나리오에만 사용할 수 있습니다.

1. 편집할 웹후크가 포함된 시나리오로 이동합니다.
1. 시나리오의 트리거 모듈에서 Webhook 필드 옆에 있는 드롭다운을 클릭하고 **항목 편집**&#x200B;을 선택합니다.

   Webhook의 구성 창이 열리고 기존 구성이 채워집니다.

1. 웹후크를 원하는 대로 편집합니다.
1. **저장**&#x200B;을 클릭하여 웹후크를 저장하고 모듈로 돌아갑니다.

### 웹후크 목록에서 웹후크 편집

1. 왼쪽 탐색에서 **Webhooks** ![Webhooks 아이콘](assets/webhooks-icon.png)을 선택합니다.
1. 편집할 웹후크 옆에 있는 확인란을 클릭합니다.
1. 화면 하단의 파란색 배너에서 **편집**&#x200B;을 클릭합니다.
1. 웹후크를 원하는 대로 편집합니다.
1. 웹후크를 저장하고 웹후크 목록으로 돌아가려면 **저장**&#x200B;을 클릭합니다.

## 웹후크의 우선 순위 설정

작업자 풀의 모든 시나리오가 하나의 큐를 공유합니다. 많은 시나리오가 작업자를 위해 경쟁할 때 우선 순위가 높은 웹후크의 메시지가 먼저 처리됩니다. 이미 진행 중인 실행은 중단되지 않습니다.

**Webhooks** 페이지의 **우선 순위** 열에서 Webhook의 우선 순위를 설정했습니다. 팀 관리자, 조직 관리자 및 조직 소유자는 Webhook의 우선 순위를 변경할 수 있습니다.

자세한 내용은 문서 속도 향상 시나리오에서 [Webhook 우선 순위](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#webhook-priority)를 참조하십시오.
