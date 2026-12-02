---
title: 데이터 구조
description: 데이터 구조는 Adobe Workfront Fusion으로 전송되는 데이터의 형식을 자세히 설명하는 문서입니다. 이 문서를 기반으로 시나리오 편집기는 어떤 모듈이 어떤 종류의 데이터를 반환하거나 수신하는지 파악할 수 있습니다. 데이터 구조 문서는 JSON, XML, CSV 및 기타 데이터와 같은 데이터 형식을 직렬화/구문 분석하는 데 가장 일반적으로 사용됩니다.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# 데이터 구조

데이터 구조는 Adobe Workfront Fusion에서 처리되는 데이터의 형식을 자세히 설명하는 문서 또는 패턴입니다. 이 문서를 기반으로 시나리오 편집기는 어떤 모듈이 어떤 종류의 데이터를 반환하거나 수신하는지 파악할 수 있습니다. 데이터 구조 문서는 JSON, XML, CSV 및 기타 데이터와 같은 데이터 형식을 직렬화/구문 분석하는 데 가장 일반적으로 사용됩니다.

데이터 구조 페이지 또는 데이터 구조 지정이 필요한 모듈의 설정에서 데이터 구조를 만들 수 있습니다.

지원되는 데이터 형식은 [데이터 형식](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md) 문서에 설명되어 있습니다.


## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td> <p>모든 Adobe Workfront 워크플로 패키지 및 모든 Adobe Workfront 자동화 및 통합 패키지</p><p>Workfront Ultimate</p><p>Workfront Prime 및 Select 패키지 및 Workfront Fusion 추가 구매.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td> <p>표준</p><p>작업 이상</p> </td> 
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

## 데이터 구조 보기 및 관리

데이터 구조 페이지에는 팀이 소유한 데이터 구조가 나열됩니다. 각 구조에 대해 구조의 이름, ID 및 Strict 모드 활성화 여부가 목록에 표시됩니다.

데이터 구조를 보고 관리하려면 다음을 수행합니다.

1. 왼쪽 패널에서 **[!UICONTROL 데이터 구조]**&#x200B;를 클릭합니다.
1. (선택 사항) 데이터 구조를 만들려면 **데이터 구조 만들기**&#x200B;를 클릭합니다.

   데이터 구조를 만드는 방법에 대한 지침은 데이터 저장소 만들기 및 관리 문서에서 [데이터 구조 설정](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)을 참조하십시오.
1. (선택 사항) 목록에서 데이터 구조를 찾으려면 **[!UICONTROL 검색]** 필드에 해당 이름 또는 ID를 입력하십시오.
1. (선택 사항) Strict 모드가 활성화되었거나 비활성화된 구조만 표시하려면 **Strict** 열의 헤더에서 드롭다운을 클릭한 다음 필터링할 Strict 상태를 선택하여 목록을 필터링합니다.
1. (선택 사항) 구조의 필드와 중첩된 콘텐츠를 보려면 해당 구조에 대해 **[!UICONTROL 구조 보기]**&#x200B;를 클릭합니다.
1. (선택 사항) 구조가 사용되는 위치를 보려면 해당 구조에 대한 **[!UICONTROL 종속 항목 보기]**&#x200B;를 클릭합니다.

   구조를 참조하는 데이터 저장소 및 시나리오가 나열됩니다. 데이터 저장소 또는 시나리오를 클릭하여 엽니다.

1. (선택 사항) 구조의 필드나 Strict 설정을 변경하려면 해당 데이터 구조 옆에 있는 확인 표시를 클릭한 다음 화면 하단의 막대에서 **편집**&#x200B;을 클릭합니다.

   기존 데이터 저장소나 시나리오가 변경 사항의 영향을 받을 수 있는 경우 저장하기 전에 경고가 나타납니다.

1. (선택 사항) 구조를 삭제하려면 해당 데이터 구조 옆에 있는 확인 표시를 클릭한 다음 화면 하단의 막대에서 **삭제**&#x200B;를 클릭합니다.

   * 데이터 저장소에서 사용하는 구조는 삭제할 수 없습니다.
   * 시나리오가 구조를 사용하는 경우 경고가 표시됩니다. 계속하려면 **[!UICONTROL 삭제]**&#x200B;를 선택하십시오.
   * Fusion에서 구조가 사용 중인지 여부를 확인할 수 없는 경우 구조를 삭제하지 않습니다.

1. (선택 사항) 여러 구조를 한 번에 삭제하려면 삭제할 데이터 구조 옆에 있는 확인 표시를 클릭한 다음 화면 맨 아래에 있는 막대에서 **삭제**&#x200B;를 클릭합니다.

   Fusion은 삭제할 수 없는 구조를 건너뜁니다. 완료되면 요약에 삭제된 항목, 건너뛴 항목 및 실패한 항목이 나열됩니다.

## 데이터 구조 생성기

데이터 구조를 항상 만들 필요는 없습니다. Workfront Fusion은 기존 데이터에서 데이터 구조를 생성할 수 있습니다. 데이터 샘플을 제공하면 생성기가 해당 데이터 샘플을 기반으로 데이터 구조를 자동으로 만듭니다. 그런 다음 필요한 경우 생성된 데이터 구조를 수동으로 수정할 수 있습니다.

데이터 구조를 생성하려면 문서 데이터 저장소에서 [데이터 구조 설정](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)을 참조하십시오.

![데이터 구조 생성기](assets/data-structure-generator-350x341.jpg)
