---
title: 시나리오 편집기
description: 시나리오 편집기를 사용하면 시각적 인터페이스에서 시나리오를 만들고 편집할 수 있습니다.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 3%
---
# 시나리오 편집기

시나리오 편집기를 사용하면 시각적 인터페이스에서 시나리오를 만들고 편집할 수 있습니다.

새로운 시나리오 편집기 환경:

![새 시나리오 편집기](assets/scenario-editor-new.png)

클래식 시나리오 편집기 환경

![시나리오 편집기](assets/scenario-editor.jpg)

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
   <p>조직에 Workfront 자동화 및 통합이 포함되지 않은 Select 또는 Prime Workfront 패키지가 있는 경우 Adobe Workfront Fusion을 구매해야 합니다.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

이 테이블의 정보에 대한 자세한 내용은 [설명서의 액세스 요구 사항](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 새로운 경험 및 기존 경험

Workfront Fusion에서 시나리오 편집기를 새 경험으로 전환합니다. 이 전환 중에 클래식 경험과 새 경험을 모두 사용할 수 있으며 언제든지 전환할 수 있습니다. 새 경험을 사용하는 것이 좋습니다.

새 경험에는 다음이 포함됩니다.

* 카드 스타일 모듈, 미니맵 및 확대/축소 컨트롤이 포함된 재설계된 캔버스.
* 찾기 및 바꾸기, 코드 조각, 실행 취소/다시 실행 등을 포함하는 새 시나리오 편집기 컨트롤입니다.
* AI에게 묻기 버튼.
* 카테고리 탐색과 즐겨찾기를 인라인으로 표시하는 기능으로 업데이트된 커넥터 선택기.
* 모양 설정을 따르는 어두운 모드.
* Designer 설정 - 캔버스 배경, 링크 스타일, 텍스트 크기 등을 사용자 지정할 수 있습니다.
* 다른 사용자에 대해 시나리오를 변경하지 않고 정렬할 수 있는 시나리오의 자체 레이아웃입니다.
* 모듈 브라우저에서 시작할 수 있는 즐겨찾기.
* 캔버스에서 원하는 위치에 추가할 수 있습니다.
* 라우터를 접어 경로를 숨길 수 있습니다.
* 시나리오 실행을 보여주는 패널인 [실시간 추적](/help/workfront-fusion/manage-scenarios/live-trail.md).
* 이제 시나리오 편집기에 빌드된 여러 개발자 도구입니다.
* 시나리오 설정에서 켤 수 있는 임시 디버그 로그.
* 일반적인 패널 작업에 대한 모듈 이름, 매핑된 값, 모듈 설정, 필터 조건 및 키보드 단축키를 찾는 검색입니다.

클래식 경험과 새 경험 간을 전환하려면 다음을 수행하십시오.

1. 시나리오 편집기에서 오른쪽 상단 모서리에서 **[!UICONTROL 새 디자인 시도]** 토글을 찾습니다.
1. 토글을 클릭하여 새 경험으로 전환합니다.
1. 클래식 경험으로 돌아가려면 토글을 다시 클릭합니다.

전환할 때 시나리오가 다시 로드됩니다. 선택은 사용자를 위해 저장되므로 팀 동료가 보는 경험은 변경되지 않습니다. 전환한다고 해서 시나리오 자체가 변경되는 것은 아닙니다.

토글이 표시되지 않으면 조직에서 아직 새 경험을 사용하지 못할 수 있습니다. Workfront Fusion 관리자에게 문의하십시오.

## 새 경험에서 시나리오 편집기 사용(권장)

* [시나리오 편집기를 열고 모듈을 추가합니다.](#open-the-scenario-editor-and-add-a-module)
* [사용 가능한 시나리오 편집기 작업](#available-scenario-editor-actions)

### 시나리오 편집기를 열고 모듈을 추가합니다.

1. 왼쪽 패널에서 **[!UICONTROL 시나리오]** ![시나리오 아이콘](assets/scenarios-icon.png)을 클릭합니다.
1. 자리 표시자 모듈을 클릭하여 앱 및 서비스 목록을 엽니다.
1. 시작할 앱 또는 서비스를 선택합니다.

   * 왼쪽의 패널을 사용하여 카테고리별로 탐색합니다([!UICONTROL 즐겨찾기], [!UICONTROL 모든 앱], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative 및 콘텐츠], [!UICONTROL Adobe 클라우드 서비스], [!UICONTROL 생성 AI] 또는 [!UICONTROL 기본 제공]).
   * 검색 상자에 검색어를 입력하여 목록을 필터링합니다.
   * 즐겨찾기에 커넥터를 추가하려면 해당 커넥터를 마우스로 가리킨 다음 커넥터 옆에 있는 별 아이콘을 클릭합니다.

   모듈 구성에 대한 자세한 내용은 [모듈 구성](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)을 참조하십시오.

### 사용 가능한 시나리오 편집기 작업

* [작업 편집](#editing-actions)
* [일정 조정](#scheduling)
* [컨트롤](#controls)
* [도구](#tools)
* [즐겨찾기](#favorites)
* [AI에 묻기](#ask-ai)
* [캔버스 탐색](#canvas-navigation)
* [캔버스 표시](#canvas-display)
* [Designer 설정](#designer-settings)
* [시나리오의 사용자 고유 레이아웃](#your-own-layout-of-a-scenario)
* [키보드 단축키](#keyboard-shortcuts)

#### 작업 편집

이러한 작업은 아래 도구 모음이 아니라 화면 상단에서 사용할 수 있습니다.

![화면 상단](assets/top-bar-new.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 시나리오 이름 | 시나리오 이름은 화면 왼쪽 상단에 표시됩니다. 시나리오 이름을 변경하려면 이름을 클릭하고 새 이름을 입력합니다. |
| 간결한 보기 | 캔버스의 모듈이 작은 타일로 축소되고 격자가 촘촘해지며 잘리지 않고 긴 모듈 이름이 줄바꿈되는 보기를 전환합니다. 보기를 전환해도 시나리오가 다시 로드되지 않습니다. 작게 보기 선택 사항은 사용자에게만 저장됩니다. 자세한 내용은 [자신의 시나리오 레이아웃](#your-own-layout-of-a-scenario)을 참조하세요. |
| Designer 설정 | Designer 설정 패널을 열어 캔버스의 모양과 시나리오를 배열하는 방법을 사용자 지정합니다. 자세한 내용은 [Designer 설정](#designer-settings)을 참조하세요. 톱니바퀴 아이콘은 **[!UICONTROL 작게 보기]** 토글 옆에 있습니다. |
| 피드백 | 새 경험에 대한 피드백을 보냅니다. 이 버튼은 시나리오 편집기의 오른쪽 상단, 간단히 보기 토글 옆에 있습니다. |
| </br>![실행 취소 아이콘](assets/undo-icon.png) 실행 취소 | 가장 최근 작업, 가장 최근 작업을 먼저 실행 취소합니다. 현재 세션에서만 작업을 실행 취소할 수 있습니다. |
| </br>![다시 실행 아이콘](assets/redo-icon.png) 다시 실행 | 최근 작업을 다시 실행합니다. 현재 세션에서만 작업을 재실행할 수 있습니다. |
| 기록 </br>![기록 편집 아이콘](assets/edit-history-icon.png) | 이 세션의 변경 사항 기록을 봅니다. 모든 세션 변경 내용을 실행 취소할 수도 있습니다. |

#### 일정 조정

![일정 패널](assets/new-scheduling-area.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 한 번 실행 | 한 번 실행은 새 디자인에서 아이콘 전용입니다. 아이콘 위로 마우스를 가져가면 **[!UICONTROL 한 번 실행]** 도구 설명을 볼 수 있습니다. 여기에서 시나리오를 테스트하고 활성화하기 전에 예상대로 실행되는지 확인할 수 있습니다 |
| 활성화 토글 | 시나리오를 활성화 또는 비활성화합니다. 시나리오가 활성화되면 해당 스케줄에 따라 실행됩니다. |
| 시나리오 예약 | 기본적으로 폴링 트리거가 있는 시나리오는 15분마다 실행됩니다. 활성화된 시나리오가 실행되는 시기와 빈도를 정의하여 이를 변경할 수 있습니다. 폴링된 Fusion 시나리오는 5분마다 실행되도록 예약할 수 있습니다. 자세한 내용은 [시나리오 예약](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)을 참조하십시오. |

#### 컨트롤

이러한 컨트롤 중 일부를 보려면 컨트롤 영역에서 세 점 아이콘을 클릭해야 할 수 있습니다.

![컨트롤 패널](assets/controls-new.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 저장합니다. <p>![저장 아이콘](assets/save-icon-new.png)</p> | <p>시나리오를 저장하면 나중에 액세스해야 하는 경우 3점 메뉴 아래에서 새 버전을 사용할 수 있습니다. 다음 시나리오 버전을 만든 후 60일 동안 이전에 저장된 시나리오 버전을 사용할 수 있습니다. </p><p>감사 목적으로 60일 이상 시나리오 버전 기록을 유지하려면 시나리오의 블루프린트를 다른 위치에 저장하고 보관하는 것이 좋습니다.</p> |
| 시나리오 설정 <p>![시나리오 설정 아이콘](assets/scenario-settings-icon-new.png)</p> | 시나리오 설정 패널에는 시나리오에 대한 고급 설정이 포함되어 있습니다. 사용 가능한 설정에 대한 자세한 내용은 [시나리오 설정 구성](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)을 참조하십시오. 요청 및 응답 세부 사항은 실행될 때마다 유지되지 않습니다. 시나리오의 일반 실행에 대해 수집하려면 임시 디버그 로그를 켭니다. 자세한 내용은 [임시 디버그 로그](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs)를 참조하십시오. |
| 참고 <p>![메모 아이콘](assets/notes-icon-new.png)</p> | 시나리오에 대해 메모를 합니다. 다른 사용자는 시나리오에 있을 때 이러한 메모를 볼 수 있습니다. 새 경험에서는 캔버스의 어디에나 메모를 배치할 수 있으며 이 단추를 사용하여 모든 메모를 표시하거나 숨길 수 있습니다. 자세한 내용은 [시나리오에 메모 추가](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md)를 참조하십시오. |
| 자동 정렬 <p>![자동 정렬 아이콘](assets/auto-align-icon-new.png)</p> | 시나리오에서 모듈을 자동 정렬합니다. 간격은 [Designer 설정](#designer-settings)의 **[!UICONTROL 자동 정렬을 위한 간격]** 설정에 의해 설정됩니다. 자동 정렬은 다른 사용자에게 표시되는 레이아웃이 아니라 사용자 고유의 레이아웃만 변경합니다. 자세한 내용은 [자신의 시나리오 레이아웃](#your-own-layout-of-a-scenario)을 참조하세요. |
| 검색 <p>![검색 아이콘](assets/search-modules-icon-new.png)</p> | 검색을 엽니다(Windows의 경우 **Ctrl + K** 또는 Mac의 경우 **⌘K** 누름). 이름 또는 ID로 모듈을 검색합니다. 또한 시나리오의 모든 매핑된 값, 모든 모듈 설정 및 모든 필터 조건을 찾습니다. 각 결과는 일치하는 텍스트가 강조 표시된 _Mapper · 승인 ID_&#x200B;와 같이 일치하는 위치를 보여 줍니다. 필터는 자체 섹션에 나열됩니다. 값을 사용하는 모든 위치를 찾으려면 `{{1.name}}` 등의 참조를 붙여 넣으십시오. 검색은 정확히 해당 참조를 찾지만 `{{21.name}}` 또는 `{{1.names}}`은(는) 찾지 않습니다. 결과를 클릭하여 모듈 또는 필터를 엽니다. 일치하는 필드는 간단히 강조 표시되고 스크롤되어 표시됩니다. 화살표 키를 사용하여 필터 결과를 이동할 때 캔버스에 필터와 연결되는 두 모듈이 표시됩니다. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| 찾기 및 바꾸기 <p>![찾기 및 바꾸기 아이콘](assets/find-and-replace-icon-new.png)</p> | <p>시나리오 모듈에서 변수, 매핑된 값 소스 또는 연결을 검색하고 바꿉니다. 탭을 사용하여 다음을 수행합니다.</p><ul><li>전체 시나리오 또는 하나의 모듈에서 매핑된 변수를 바꿉니다.</li><li>한 소스 모듈에서 다른 소스 모듈로 참조를 다시 매핑합니다.</li><li>동일한 앱에서 호환되는 모듈 하나 또는 모두에 연결을 복사합니다.</li></ul><p>패널은 변경하기 전에 영향을 받을 모듈을 미리 봅니다. 미리 보기에서 행을 선택하여 캔버스의 해당 모듈로 이동합니다.</p> <p>자세한 내용은 [시나리오에서 변수, 원본 및 연결 찾기 및 바꾸기](/help/workfront-fusion/manage-scenarios/find-and-replace.md)를 참조하십시오.</p> |
| 스니펫 <p>![코드 조각 아이콘](assets/snippets-icon-new.png)</p> | <p>스니펫은 단위로 저장되는 시나리오 섹션입니다. 모듈을 만들려면 모듈을 선택하고 코드 조각으로 저장합니다. [코드 조각] 패널에서 검색, 태그 지정, 미리 보기, 고정, 정렬 및 드래그하여 놓기 작업을 수행하고 가져올 수 있습니다. 팀이나 조직과 스니펫을 공유하거나 다른 사용자에게 직접 복사본을 보낼 수 있습니다. 공유 스니펫은 자체 탭에 표시됩니다.</p> <p>자세한 내용은 [코드 조각과 함께 시나리오 섹션 저장 및 재사용](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md)을 참조하십시오.</p> |
| 흐름 설명 <p>![흐름 설명 아이콘](assets/explain-flow-icon-new.png)</p> | 움직이는 점이 시나리오를 통해 데이터가 이동하는 방식을 보여 주는 애니메이션을 봅니다. |
| 블루프린트 내보내기 <p>![블루프린트 내보내기 아이콘](assets/export-blueprint-icon-new.png)</p> | 현재 시나리오의 블루프린트를 내보냅니다. 자세한 내용은 [모듈 또는 시나리오 복사](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md)를 참조하십시오. |
| Headless 템플릿으로 내보내기 <p>![Headless 템플릿 아이콘으로 내보내기](assets/export-as-headless-template-icon-new.png)</p> | 시나리오를 Headless 템플릿으로 내보냅니다. |
| 블루프린트 가져오기 <p>![블루프린트 가져오기 아이콘](assets/import-blueprint-icon-new.png)</p> | 이전에 내보낸 시나리오 블루프린트를 가져옵니다. 자세한 내용은 [모듈 또는 시나리오 복사](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md)를 참조하십시오. |
| DevTool <p>![DevTool 아이콘](assets/devtool-icon-new.png)</p> | DevTool을 사용하면 시나리오의 모든 수동 실행을 확인하고, 수행된 모든 작업을 검토하고, 수행된 모든 API 호출의 세부 정보를 볼 수 있습니다. 오류를 일으킨 모듈, 작업 또는 단일 응답을 확인하고 해당 지식을 사용하여 시나리오를 구체화할 수 있습니다. 자세한 내용은 [시나리오 디버그](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md)를 참조하십시오. |
| 이전 버전 <p>![이전 버전 아이콘](assets/previous-version-icon-new.png)</p> | 이 시나리오의 이전 버전을 봅니다. 자세한 내용은 [시나리오 버전 보기 및 관리](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md)를 참조하십시오. |

#### 도구

![도구 패널](assets/tools-new.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 흐름 제어 | 설정을 구성하여 시나리오의 데이터 흐름 방식을 제어합니다. 자세한 내용은 [흐름 제어](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md)를 참조하십시오. |
| 도구 | 도구 섹션에는 시나리오를 향상시킬 수 있는 몇 가지 유용한 모듈이 포함되어 있습니다. 자세한 내용은 [도구](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md)를 참조하세요. |
| 텍스트 구문 분석기 | 텍스트 파서 도구를 사용하여 다른 시나리오 모듈에서 사용할 텍스트를 구문 분석합니다. 자세한 내용은 [텍스트 구문 분석기](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md)를 참조하십시오. |

#### 즐겨찾기

![즐겨찾기 패널](assets/favorites-new.png)

즐겨찾기를 사용하여 자주 사용하는 앱에 빠르게 액세스할 수 있습니다.

앱을 시작하려면:

1. 캔버스에서 빈 위치를 마우스 오른쪽 단추로 클릭하고 **[!UICONTROL 모듈 추가]**&#x200B;를 선택하여 모듈 브라우저를 엽니다.
1. 앱 이름 옆에 있는 별표를 선택합니다.

   별표가 표시된 앱은 모듈 브라우저 상단의 **[!UICONTROL 즐겨찾기]** 목록과 하단 도구 모음의 **[!UICONTROL 즐겨찾기]** 섹션에 표시됩니다.

즐겨찾기에서 앱을 제거하려면 별표를 다시 선택하십시오.

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 즐겨 찾는 앱 | 내가 출연한 앱이 여기에 표시됩니다. |
| 즐겨찾기 아이콘 추가 | 즐겨찾기 섹션에 추가할 다른 앱을 선택하려면 이 아이콘을 클릭하십시오. |
| 오버플로 아이콘 | 도구 모음에 맞출 수 있는 것보다 더 많은 즐겨찾기가 있는 경우 나머지 즐겨찾기에 액세스할 수 있도록 오버플로(점 3개) 아이콘이 표시됩니다. |

다음 사항에 유의하십시오.

* 모든 조직의 즐겨찾기 목록이 한 개 있습니다. 여러 브라우저 및 장치에서 팔로우합니다.
* 흐름 제어 및 도구와 같은 기본 제공 도구를 시작할 수 있습니다. 모듈 브라우저의 **[!UICONTROL 즐겨찾기]** 목록에 나타납니다. 도구 모음에 해당 단추들이 이미 있습니다.
* 한 조직에만 존재하는 사용자 정의 앱은 해당 조직에서만 즐겨찾기에 표시됩니다.
* 즐겨찾기가 비어 있습니다. 이 변경 전에 표시한 즐겨찾기는 이월되지 않았습니다.

#### AI에 묻기

![AI 요청 단추](assets/ask-ai-new.png)

Adobe의 AI 도우미를 열려면 **AI에게 묻기**&#x200B;를 클릭하십시오. 조직의 AI 설정에 따라 이 옵션을 사용하지 못할 수 있습니다.

#### 캔버스 탐색

![캔버스 탐색 컨트롤](assets/canvas-navigation-new.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 확대/축소 | 캔버스 보기를 확대 또는 축소합니다. |
| 포커스 | 화면에서 전체 시나리오에 맞는 보기로 돌아갑니다. |
| 미니맵 | 전체 시나리오의 축소판 개요를 봅니다. 미니맵은 현재 뷰포트를 표시합니다. 캔버스 안을 클릭하거나 드래그하여 캔버스 안을 이동합니다. |

#### 캔버스 표시

또한 새 캔버스는 작업 시 시나리오가 표시되는 방식을 변경합니다.

| 기능 | 세부 사항 |
| ---------- | ---------- |
| 모듈 카드 | 각 모듈은 앱 아이콘, 모듈 이름, 설명 및 모듈 ID를 표시하는 가로 카드입니다. 라우터는 작은 분기 타일로 표시되고 디렉티브는 작은 악센트 카드로 표시됩니다. |
| 링크 | 모듈 간의 링크는 구부러지고 방향을 표시하는 화살표로 끝납니다. 오류 처리기 링크는 파선입니다. |
| 모듈 상태 | 녹색, 노란색 및 빨간색 지표는 각 모듈의 상태를 보여 줍니다. |
| 확대/축소 세부 정보 | 카드 세부 정보는 확대할 때 표시됩니다. 축소하면 모듈이 아이콘으로 간소화되므로 전체 시나리오를 계속 볼 수 있습니다. |
| 라우터 접기 | 편집 모드에서 라우터를 접어 경로를 숨길 수 있습니다. 자세한 내용은 [라우터 접기](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router)를 참조하십시오. |
| 다크 모드 | 캔버스는 Adobe 환경 설정 아래의 모듈 카드, 링크, 패널, 컨트롤 및 상태 정보를 포함한 어두운 모양 설정을 따릅니다. |
| 모듈 또는 필터 열기 | 모듈을 열면 캔버스가 더 이상 이동하지 않습니다. 대신 모듈은 움직이는 파선 윤곽선을 가져옵니다. 필터를 열면 연결의 해당 레이블이 동일한 아웃라인을 받습니다. 윤곽선 색상은 모듈의 색상과 일치하며 밝은 모드와 어두운 모드에서 계속 보이도록 자동으로 조정됩니다. |
| 오른쪽 패널 | 모듈 설정, 모듈 검사, 모듈 브라우저, 찾기 및 바꾸기, 코드 조각, [라이브 추적](/help/workfront-fusion/manage-scenarios/live-trail.md) 및 요청 및 응답 세부 정보가 캔버스 오른쪽의 같은 패널에서 열립니다. </br>패널의 크기를 조정하려면 왼쪽 가장자리를 끌어서 더 넓거나 좁게 만들거나 가장자리를 두 번 클릭하여 기본 폭으로 돌아갑니다. 다른 브라우저에서 로그인할 때를 포함하여 너비가 기억됩니다. 더 작은 화면에서는 패널이 자동으로 창에 맞습니다. 패널이 최대화되는 동안에는 패널의 너비를 변경할 수 없습니다. |

#### Designer 설정

Designer 설정은 새 시나리오 편집기의 모양과 동작을 변경합니다. 설정은 사용자를 위해 저장되고 모든 시나리오에 적용됩니다. 여러 브라우저와 장치에서 팔로우합니다. 그들은 시나리오나 팀원들이 보는 것을 절대 바꾸지 않습니다. 내역 및 미완료 실행에서 실행을 보는 경우에도 설정을 사용할 수 있습니다.

Designer 설정을 열려면 **[!UICONTROL 자세히 보기]** 옆에 있는 톱니바퀴 단추를 클릭합니다.

![Designer 설정 아이콘](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>이 단추가 표시되지 않으면 조직에서 이 기능을 활성화하지 않은 것입니다.

캔버스 설정:

| 설정 | 세부 사항 |
| ---------- | ---------- |
| [!UICONTROL 배경 패턴] | 점, 격자 또는 패턴 없음을 선택합니다. |
| [!UICONTROL 배경색] | 기본 회색, 원으로 표시된 7가지 색 중 하나 또는 **[!UICONTROL 사용자 지정 색]**&#x200B;을 선택하십시오. Workfront Fusion은 가독성을 위해 밝은 색상 또는 어두운 색상을 사용합니다. |
| [!UICONTROL 배경 색조] | **[!UICONTROL 미묘한]**, **[!UICONTROL 보통]** 또는 **[!UICONTROL 강한]**&#x200B;을 선택하세요. |
| [!UICONTROL 고대비] | 캔버스의 대비를 높이려면 켜십시오. |
| [!UICONTROL 미니 맵] | 캔버스의 오른쪽 아래 모서리에 있는 미니 맵을 표시하거나 숨깁니다. |
| [!UICONTROL 드래그할 때 눈금에 맞춤] | 모듈을 드래그할 때 그리드에 스냅합니다. 이 경우 점 또는 격자 배경 패턴이 필요합니다. |
| [!UICONTROL 모듈 ID 표시] | 캔버스에 각 모듈의 ID를 표시합니다. |

레이아웃 설정:

| 설정 | 세부 사항 |
| ---------- | ---------- |
| [!UICONTROL 자동 정렬을 위한 간격] | **[!UICONTROL 고정]**, **[!UICONTROL 보통]** 또는 **[!UICONTROL 느슨함]**&#x200B;을 선택하세요. 편집하는 동안 캔버스는 즉시 다시 정렬됩니다. 그렇지 않으면 다음에 자동 정렬할 때 간격이 적용됩니다. |
| [!UICONTROL 링크 스타일] | <p>**[!UICONTROL 곡선]** 또는 **[!UICONTROL 직선]**&#x200B;을 선택하세요. 직선 링크에는 둥근 모서리가 있습니다.</p><p>이 설정은 링크가 점 행으로 표시되는 EMS 브랜드 경험에 표시되지 않습니다.</p> |
| [!UICONTROL 텍스트 크기] | **[!UICONTROL 작게]**, **[!UICONTROL 보통]** 또는 **[!UICONTROL 크게]**&#x200B;를 선택하십시오. |

모든 설정을 원래 값으로 되돌리려면 Designer 설정 하단에서 **[!UICONTROL 기본값으로 재설정]**&#x200B;을 클릭합니다.

#### 시나리오의 사용자 고유 레이아웃

새 경험에서는 시나리오를 정렬하는 방법이 사용자에게만 저장됩니다. 다음 작업은 자신의 레이아웃만 변경합니다.

* 모듈 이동
* 자동 정렬
* 콤팩트 보기 켜기 또는 끄기
* 접거나 펼치는 라우터

이러한 변경 사항은 자동으로 저장됩니다. 시나리오 변경으로 계산되지 않고, 저장하지 않은 변경 사항 경고가 표시되지 않으며, 새 시나리오 버전을 만들지 않습니다. 모듈을 추가, 제거 및 설정해도 모든 사용자가 시나리오를 변경할 수 있습니다.

다음 사항에 유의하십시오.

* 실행 취소 및 재실행은 모듈을 이동하는 것이 아니라 시나리오에 대한 변경 사항에 적용됩니다.
* 시나리오에 대한 보기 전용 액세스 권한이 있는 경우 여전히 작은 보기를 켜거나 끄고 라우터를 직접 접을 수 있습니다. 모듈을 이동하려면 편집 액세스 권한이 필요합니다.
* 기록 및 미완료 실행은 시나리오의 배열을 보여줍니다.
* 동일한 브라우저에서 확대/축소 레벨 및 왼쪽에 시나리오가 다시 열립니다.

##### 레이아웃 공유

Designer 설정의 **[!UICONTROL 내 레이아웃]** 섹션에는 다음 옵션이 있습니다.

| 옵션 | 세부 사항 |
| ---------- | ---------- |
| [!UICONTROL 기본 레이아웃으로 설정] | 사용자가 시나리오를 직접 정렬할 때까지 표시되는 시나리오의 기본 레이아웃으로 배열을 저장합니다. 이렇게 하면 시나리오도 저장됩니다. 시나리오에 대한 편집 액세스 권한이 필요합니다. |
| [!UICONTROL 공유 레이아웃으로 재설정] | 배열을 삭제하고 시나리오의 기본 레이아웃을 표시합니다. 이 옵션은 시나리오를 직접 정렬한 후에만 나타납니다. |

##### 기본 레이아웃 소유자

**[!UICONTROL 기본 레이아웃으로 설정]**&#x200B;을(를) 가장 최근에 선택한 사용자가 기본 레이아웃을 소유합니다. 일반적으로 시나리오를 만든 사용자입니다. 소유자가 모듈을 이동하면 모든 사용자에 대한 기본 레이아웃이 변경됩니다. **[!UICONTROL 내 레이아웃]** 섹션은 소유자에게 &quot;이 시나리오의 기본 레이아웃을 설정했으므로 변경 사항은 모든 사람에게 업데이트됩니다.&quot;라고 알립니다.

클래식 경험은 항상 기본 레이아웃을 표시합니다.

#### 키보드 단축키

이러한 단축키를 사용하면 마우스를 이동하지 않고도 패널에서 작업할 수 있습니다.

| 바로 가기(Mac / Windows) | 기능 |
| ---------- | ---------- |
| **⌘Enter** / **Ctrl + Enter** | 열려 있는 패널(**OK**&#x200B;와 동일)을 확인합니다. 입력하는 동안 작동합니다. 패널을 열지 않은 상태에서 시나리오가 한 번 실행됩니다. |
| **Esc** | 저장하지 않고 열려 있는 패널을 닫습니다. 매핑 패널이 열려 있으면 해당 패널만 닫습니다. |
| **⌥←** / **⌥→**(Mac), **Alt + ←** / **Alt + →**(Windows) | 패널을 확인하고 이전 또는 다음 모듈을 엽니다. 패널 헤더의 **‹ ›** 단추로도 사용할 수 있습니다. 커서가 텍스트 필드에 없는 경우에 작동합니다. |
| **⌘Shift + Enter** / **Ctrl + Shift + Enter** | 열린 패널을 확인하고 시나리오를 한 번 실행합니다. 패널에 오류가 있으면 아무 것도 실행되지 않습니다. |
| **⌘K** / **Ctrl + K** | 검색을 엽니다. |
| **?** | 모든 시나리오 디자이너 바로 가기 목록을 표시합니다. 점 3개 메뉴의 **키보드 단축키**&#x200B;에서도 사용할 수 있습니다. |

* 넓은 패널에는 확인 및 취소 단축키가 맨 아래에 표시됩니다.
* **한 번 실행** 및 **저장** 단추는 도구 설명에 바로 가기를 표시합니다.
* 다음 또는 이전 모듈로 이동하여 패널이나 화면 외부에 숨겨두면 캔버스가 표시될 만큼 충분히 이동합니다.

## 클래식 경험에서 시나리오 편집기 사용

* [시나리오 편집기를 열고 모듈을 추가합니다(클래식).](#open-the-scenario-editor-and-add-a-module-classic)
* [사용 가능한 시나리오 편집기 작업(클래식)](#available-scenario-editor-actions-classic)

### 시나리오 편집기를 열고 모듈을 추가합니다(클래식).

1. 왼쪽 패널에서 **[!UICONTROL 시나리오]** ![시나리오 아이콘](assets/scenarios-icon.png)을 클릭합니다.
1. 물음표 아이콘 ![물음표 아이콘](assets/question-mark-full-size.png)을 클릭한 다음 시작할 앱 또는 서비스를 찾아 클릭합니다. 모듈 구성에 대한 자세한 내용은 [모듈 구성](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)을 참조하십시오.

### 사용 가능한 시나리오 편집기 작업(클래식)

* [시나리오 실행(클래식)](#run-your-scenario-classic)
* [예약(클래식)](#scheduling-classic)
* [컨트롤(클래식)](#controls-classic)
* [도구(클래식)](#tools-classic)
* [즐겨찾기(클래식)](#favorites-classic)

#### 시나리오 실행(클래식)

![시나리오 실행 단추](assets/run-your-scenario.png)

| 액션 | 세부 사항 |
|----------|----------|
| 시나리오 테스트 실행 | 활성화하기 전에 시나리오가 예상대로 실행되는지 확인하십시오. 활성화되면 시나리오는 일정에 따라 실행됩니다. 모든 것이 예상대로 실행되지 않으면 [오류 처리 추가](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md)를 참조하여 오류를 처리하는 방법을 알아보십시오. |

#### 예약(클래식)

![일정 패널](assets/scheduling-scenario-editor.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 시나리오 예약 | 기본적으로 시나리오는 15분마다 실행됩니다. 활성화된 시나리오가 실행되는 시기와 빈도를 정의하여 이를 변경할 수 있습니다. Fusion 시나리오는 5분마다 실행되도록 예약할 수 있습니다. 자세한 내용은 [시나리오 예약](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)을 참조하십시오. |

#### 컨트롤(클래식)

이러한 컨트롤 중 일부를 보려면 컨트롤 영역에서 세 점 아이콘을 클릭해야 할 수 있습니다.

![컨트롤 패널](assets/controls-editor-scenario.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 저장합니다. <p>![저장 아이콘](assets/save-icon.png)</p> | <p>시나리오를 저장하면 나중에 액세스해야 하는 경우 3점 메뉴 아래에서 새 버전을 사용할 수 있습니다. 다음 시나리오 버전을 만든 후 60일 동안 이전에 저장된 시나리오 버전을 사용할 수 있습니다. </p><p>감사 목적으로 60일 이상 시나리오 버전 기록을 유지하려면 시나리오의 블루프린트를 다른 위치에 저장하고 보관하는 것이 좋습니다.</p> |
| 시나리오 설정 <p>![시나리오 설정 아이콘](assets/scenario-settings-icon.png)</p> | 시나리오 설정 패널에는 시나리오에 대한 고급 설정이 포함되어 있습니다. 사용 가능한 설정에 대한 자세한 내용은 [시나리오 설정 구성](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)을 참조하십시오. |
| 참고  <p>![메모 아이콘](assets/notes-icon.png)</p> | 시나리오에 대해 메모를 합니다. 다른 사용자는 시나리오에 있을 때 이러한 메모를 볼 수 있습니다. |
| 자동 정렬 <p>![자동 정렬 아이콘](assets/auto-align-icon.png)</p> | 시나리오에서 모듈을 자동 정렬합니다. |
| 검색 모듈 <p>![모듈 검색](assets/search-modules-icon.png)  </p> | 검색어를 입력하여 모듈을 찾은 다음 해당 모듈로 가져올 검색 결과를 클릭합니다. 모듈 이름, ID, 유형 또는 애플리케이션별로 검색할 수 있습니다. |
| 흐름 설명  <p>![흐름 설명 아이콘](assets/explain-flow-icon.png) </p> | 움직이는 점이 시나리오를 통해 데이터가 이동하는 방식을 보여 주는 애니메이션을 봅니다. |
| DevTool <p>![DevTool 아이콘](assets/devtool-icon.png)</p> | DevTool을 사용하면 시나리오의 모든 수동 실행을 확인하고, 수행된 모든 작업을 검토하고, 수행된 모든 API 호출의 세부 정보를 볼 수 있습니다. 오류를 일으킨 모듈, 작업 또는 단일 응답을 확인하고 해당 지식을 사용하여 시나리오를 구체화할 수 있습니다. 자세한 내용은 [시나리오 디버그](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md)를 참조하십시오. |
| 블루프린트 내보내기  <p>![블루프린트 내보내기 아이콘](assets/export-blueprint-icon.png) </p> | 현재 시나리오의 블루프린트를 내보냅니다. |
| Headless 템플릿으로 내보내기  <p>![Headless 템플릿 아이콘으로 내보내기](assets/export-as-headless-template-icon.png) </p> | 시나리오를 Headless 템플릿으로 내보냅니다. |
| 블루프린트 가져오기  <p>![블루프린트 가져오기 아이콘](assets/import-blueprint-icon.png) </p> | 이전에 내보낸 시나리오 블루프린트를 가져옵니다. |
| 이전 버전  <p>![이전 버전 아이콘](assets//previous-version-icon.png) </p> | 이 시나리오의 이전 버전을 봅니다. |

#### 도구(클래식)

![도구 패널](assets/tools-scenario-editor.png)

| 액션 | 세부 사항 |
| ---------- | ---------- |
| 흐름 제어 | 설정을 구성하여 데이터가 이동하는 방식을 제어합니다. 자세한 내용은 [흐름 제어](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md)를 참조하십시오. |
| 도구 | 도구 섹션에는 시나리오를 향상시킬 수 있는 몇 가지 유용한 모듈이 포함되어 있습니다. 자세한 내용은 [도구](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md)를 참조하세요. |
| 텍스트 구문 분석기 | 텍스트 파서 도구를 사용하여 다른 시나리오 모듈에서 사용할 텍스트를 구문 분석합니다. 텍스트 파서는 연결할 필요가 없습니다. 자세한 내용은 [텍스트 구문 분석기](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md)를 참조하십시오. |

#### 즐겨찾기(클래식)

![즐겨찾기 패널](assets/favorites-scenario-editor.png)

즐겨찾기 아이콘을 사용하여 자주 사용하는 모듈을 추가할 수 있습니다.

