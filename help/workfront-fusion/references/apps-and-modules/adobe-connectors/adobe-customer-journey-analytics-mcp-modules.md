---
title: Adobe Customer Journey Analytics Mcp 모듈
description: Adobe Customer Journey Analytics MCP 모듈을 사용하면 자연어 프롬프트를 사용하여 분석 데이터를 쿼리하고 Adobe Workfront Fusion 시나리오에서 결과를 사용할 수 있습니다.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 11%
---
# Adobe Customer Journey Analytics Mcp 모듈

Adobe Workfront Fusion의 Adobe Customer Journey Analytics MCP를 사용하여 자연어 프롬프트를 사용하여 Customer Journey Analytics(CJA)를 쿼리하고 시나리오에서 결과를 사용합니다. 명시적으로 선택하는 도구를 통해 사용 가능한 데이터 보기, 지표, 차원 및 기타 구성 요소를 검색하고 보고서를 실행하며 선택적으로 지원되는 구성 요소를 만들거나 업데이트할 수 있습니다.

앱은 Adobe IMS OAuth 서버 간 자격 증명을 사용하여 CJA에 연결합니다. 사용 가능한 데이터 및 작업은 기술 계정의 CJA 권한과 모듈에서 선택한 도구에 따라 다릅니다.

AI 제공업체는 프롬프트를 처리하고 허용하는 도구 중에서 선택합니다. CJA 자격 증명과 AI 공급자 자격 증명은 별개입니다.

시나리오 만드는 방법에 대한 지침은 [시나리오 만들기: 문서 색인](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)의 문서를 참조하십시오.

모듈에 대한 자세한 내용은 [모듈: 문서 색인](/help/workfront-fusion/references/modules/modules-toc.md)의 문서를 참조하십시오.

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
   <td role="rowheader">Adobe Workfront Fusion 라이선스</td> 
   <td>
   <p>운영 기반: 운영 기반 라이센스가 있는 조직에서 사용 가능</p>
   <p>커넥터 기반(이전): 작업 자동화 및 통합을 위한 Workfront Fusion </p>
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

Adobe Workfront Fusion 라이선스에 대한 자세한 내용은 [Adobe Workfront Fusion 라이선스](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)를 참조하십시오.

+++

## 전제 조건

* 사용할 Customer Journey Analytics 조직 및 데이터 보기에 대한 액세스 권한.
* OAuth 서버 간 자격 증명 및 Customer Journey Analytics API가 있는 Adobe Developer Console 프로젝트.
* 적절한 CJA API 제품 프로필에 할당된 기술 계정입니다.
* 구성 요소 검색 및 보고서 실행을 위한 **MCP 읽기 전용 액세스** 또는 지원되는 만들기 및 업데이트 작업을 위한 **MCP 전체 액세스**. 기술 계정은 요청하는 각 작업에 대한 기본 CJA 권한도 필요합니다.
* 모듈의 LLM 키 또는 Fusion 관리자의 Adobe 관리 AI 구성을 통해 구성된 AI 공급자입니다.

제품 프로필 구성에 대한 자세한 내용은 Adobe Analytics MCP 설명서의 [MCP 권한](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)을 참조하십시오.

## Adobe Customer Journey Analytics MCP를 Workfront Fusion에 연결 {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. **[!UICONTROL 사용자 프롬프트 처리]** 모듈에서 **[!UICONTROL 연결]** 필드 옆에 있는 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.
1. 다음 필드를 채웁니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 연결 이름]</td>
      <td>새로운 연결의 이름을 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 환경]</td>
      <td>프로덕션 환경에 연결할지 아니면 비프로덕션 환경에 연결할지 선택합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 유형]</td>
      <td>서비스 계정에 연결할지 개인 계정에 연결할지 선택합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 ID]</td>
      <td>Adobe Developer Console 서버 간 자격 증명에서 클라이언트 ID를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td>Adobe Developer Console 서버 간 자격 증명에서 클라이언트 암호를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS 조직 ID]</td>
      <td>자격 증명과 연결된 IMS 조직 ID와 사용할 CJA 조직을 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 범위]</td>
      <td><p>Adobe Developer Console에 서버 간 자격 증명에 대해 표시되는 정확한 범위 목록을 입력합니다. 자격 증명에서 범위를 복사합니다. 이전 user-OAuth 통합의 범위를 사용하지 마십시오.</p><p>기술 계정은 생성 및 업데이트를 위한 MCP 읽기 전용 액세스 또는 MCP 전체 액세스 권한과 기본 CJA 권한이 있는 CJA API 제품 프로필이 필요합니다.</p></td>
     </tr>
    </tbody>
   </table>

1. 연결을 만들고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭하세요.

이 연결은 브라우저 로그인을 사용하지 않습니다. 리디렉션 URI를 구성하거나 새로 고침 토큰을 제공할 필요가 없습니다. Workfront Fusion은 자격 증명을 사용하여 Adobe IMS에서 액세스 토큰을 가져온 다음 필요한 경우 갱신합니다.

연결을 만들면 인증이 확인되고 MCP 서버에 대한 연결이 초기화됩니다. 분석 보고서를 실행하거나 AI 제공자를 호출하지 않습니다. 연결에 성공해도 특정 도구 또는 데이터 보기가 기술 계정에 대해 승인되었음을 입증하지 못합니다.

프롬프트, 시나리오 입력 텍스트 또는 스크린샷에 클라이언트 암호, 액세스 토큰 또는 AI 공급자 키를 입력하지 마십시오.

## Adobe Customer Journey Analytics MCP 모듈 및 해당 필드

Adobe Customer Journey Analytics MCP 모듈을 구성하면 Workfront Fusion에 아래 나열된 필드가 표시됩니다. 이와 함께 앱 또는 서비스의 액세스 수준과 같은 요인에 따라 추가적인 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

현재 Adobe Customer Journey Analytics MCP 커넥터에는 모듈이 하나뿐이다. 보고 및 구성 요소 작업은 이 모듈에서 사용하는 도구입니다. 별도의 모듈이 아닙니다.

### 사용자 프롬프트 처리

이 모듈은 자연어 프롬프트를 Customer Journey Analytics에 보내고 응답을 반환합니다. AI 모델은 사용자가 선택한 도구를 사용하여 요청을 수행합니다.

이 모듈은 대화형이 아닙니다. 실행 전에 쓰기 작업을 승인하라는 채팅 세션처럼 작동하지 않습니다. 비즈니스 프로세스에 승인이 필요한 경우 데이터를 작성하거나 수정할 수 있는 단계 전에 시나리오에 승인을 빌드합니다.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL LLM 키] <i>(선택 사항, 고급)</i></td>
   <td>
    <p>AI 공급자에 대한 키를 선택합니다. Fusion 관리자가 Adobe 관리 AI를 구성한 경우에만 이 필드를 비워 둡니다.</p>
    <ul>
     <li><p><b>OpenAI 또는 Anthropic</b>: 공급자 및 API 키가 포함된 키를 선택합니다. 모델 및 토큰 설정은 키의 구성에 따라 다릅니다.</p></li>
     <li><p><b>Amazon Bedrock</b>: 지역, 액세스 키 ID 및 비밀 액세스 키가 포함된 키를 선택하십시오.</p></li>
    </ul>
    <p>CJA 자격 증명은 AI 공급자로 인증되지 않습니다. 구성된 공급자가 없으면 모듈에서 오류를 반환합니다. 프롬프트를 처리하면 AI 공급자로부터 요금이 발생할 수 있습니다.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td><p>Customer Journey Analytics 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Adobe Customer Journey Analytics MCP를 Workfront Fusion에 연결</a>을 참조하십시오.</p><p>연결을 선택하면 모듈이 도구 필드를 로드합니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 읽기 전용 도구(서버 힌트)]</td>
   <td><p>프롬프트에서 사용할 수 있는 읽기 전용 도구를 선택합니다. 사용할 수 있는 도구 수가 필드 레이블에 나타납니다. 모두 선택하려면 **[!UICONTROL 모두 선택]을 &#x200B;**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 쓰기 도구(서버 힌트)]</td>
   <td><p>프롬프트에서 구성 요소 생성 또는 업데이트와 같이 변경 작업에 사용할 수 있는 도구를 선택합니다. 필요한 도구만 선택합니다. 사용할 수 있는 도구 수가 필드 레이블에 나타납니다. 모두 선택하려면 **[!UICONTROL 모두 선택]을 &#x200B;**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">알 수 없는 권한이 있는 [!UICONTROL 도구]</td>
   <td><p>이 필드는 일부 도구에 읽기 전용 주석이 인식되지 않는 경우에만 나타납니다. 활성화하기 전에 이러한 도구를 검토하십시오.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 프롬프트 입력]</td>
   <td><p>AI가 수행할 질문이나 작업을 입력하거나 매핑합니다. 프롬프트는 최대 10,000개의 JavaScript 문자열 단위일 수 있습니다. 일부 이모지를 포함하여 일부 문자는 2로 계산됩니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 데이터 보기 ID]</td>
   <td><p>선택 사항입니다. 데이터 보기의 ID를 입력하거나 매핑합니다. 모듈은 AI 모델에 이 ID가 필요한 도구에서 이 ID를 사용하도록 지시합니다. 이는 연결이 액세스할 수 있는 데이터를 제한하지 않습니다. 액세스는 CJA에 의해 제어됩니다.</p></td>
  </tr>
 </tbody>
</table>

#### 도구 선택

* AI 모델은 사용자가 선택한 도구만 사용할 수 있습니다. 도구 없음을 선택하면 모델에 도구가 없습니다. 모든 도구를 허용한다는 의미는 아니다.
* 프롬프트에서 도구를 언급해도 도구가 활성화되지 않습니다.
* 도구 목록은 연결된 서버에서 가져옵니다. 선택한 도구를 더 이상 사용할 수 없거나 그룹을 변경하는 경우 모듈을 다시 열고 선택 항목을 새로 고칩니다.
* 그룹은 서버의 주석을 반영합니다. 도구가 무해하거나 권한이 부여되었다고 보장하지는 않습니다. 예를 들어 `setDefaultSessionDataViewId`과(와) 같은 도구는 서버에서 영구 서버 상태를 읽기 전용으로 분류하더라도 변경할 수 있습니다. 일반 보고에서는 변경하지 마십시오.
* 작성하려면 프롬프트에서 명시적으로 작업을 요청하고 필요한 도구만 선택합니다. CJA 권한은 계속 적용됩니다. 선택한 도구 목록이 강제 적용됩니다. 프롬프트에 있는 지침은 동등한 보안 경계가 아닙니다.

#### 데이터 보기

**[!UICONTROL 데이터 보기 ID]** 필드는 AI 모델을 안내합니다. 데이터 보기에 액세스할 수 있는 도구는 제한되지 않습니다.

* 하나의 데이터 보기로 작업하려면 필드에 해당 ID를 입력하고 프롬프트에서 데이터 보기를 식별합니다. 감사 추적을 확인하여 실제로 사용된 ID를 확인합니다.
* 여러 데이터 보기로 작업하려면 프롬프트에서 해당 데이터 보기를 식별하고 각 데이터 보기를 처리할지, 처음 일부만 처리할지 또는 특정 데이터 보기를 처리할지 여부를 지정합니다. **[!UICONTROL 데이터 보기 ID]** 필드를 비워 둡니다. ID 목록만으로는 모델에서 모든 ID를 확인하도록 안내하지 않습니다.
* 서로 다른 데이터 보기에서 합계를 비교할 수 있으며 겹치지 않음을 확인한 경우가 아니면 합계를 추가하지 마십시오.

#### 출력

모듈이 **[!UICONTROL Data]** 컬렉션에 결과를 반환합니다.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>자연어로 된 AI 모델의 최종 답변입니다. 보장된 보고서 스키마가 아닙니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>런타임에서 실행할 때 프롬프트, 세션 식별자, 시간 및 도구 호출을 비롯한 실행에 대한 세부 정보.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>호출된 도구, 인수, 출력, 성공 여부, 시퀀스 및 타이밍. 감사 추적의 도구 이름에는 서버 접두사가 포함될 수 있습니다. 예를 들어 <code>cja__runReport</code>은(는) 도구 필드의 <code>runReport</code>에 해당합니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>요약 카운트, 상태 및 처리 시간입니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>선택 사항입니다. 런타임에서 보고하는 AI 요청 및 토큰 수입니다. CJA 비즈니스 지표 또는 청구 내역이 아닙니다. 카운트가 누락되거나 부분적으로 표시될 수 있습니다.</td>
  </tr>
 </tbody>
</table>

보고서 결과를 확인하려면 최종 답변뿐만 아니라 감사 추적에서 도구 호출과 그 결과를 살펴보십시오. CJA 도구를 호출하지 않고도 응답이 성공할 수 있습니다.

보고 API에서 반환하는 0은 해당 데이터 보기, 지표, 필터 및 기간에 대해 유효한 결과입니다. 조직에 분석 데이터가 없다는 의미는 아닙니다. 누락된 행, 사용할 수 없는 데이터 및 도구 오류는 0이 아닙니다.

분석 결과 및 감사 추적을 중요한 데이터로 취급하고 일반적인 액세스, 보존 및 공유 제어를 적용합니다.

## 예

샘플 프롬프트입니다. 결과는 사용 권한 및 데이터에 따라 다릅니다. 자리 표시자를 사용할 권한이 있는 값으로 바꿉니다. 도구 필드의 각 예제에 대해 나열된 도구를 선택하고 쓰기 도구 및 알 수 없는 권한 도구를 선택하지 않은 상태로 둡니다.

### 예: 액세스 가능한 데이터 보기 검색

`findDataViews` 도구를 선택하고 다음 프롬프트를 사용하십시오.

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### 예: 지표 및 차원 살펴보기

`findMetrics` 및 `findDimensions` 도구를 선택하고 다음 프롬프트를 사용하십시오.

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### 예: 일일 보고서 실행

`describeCja`, `findMetrics`, `findDimensions` 및 `runReport` 도구를 선택하고 다음 프롬프트를 사용하십시오.

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

명시적 날짜를 사용하고 알고 있는 기간에 데이터가 포함되어 있습니다.

## 문제 해결

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">연결에 Adobe IMS 토큰을 가져올 수 없습니다.</td>
   <td>클라이언트 ID, 클라이언트 암호, 범위 및 조직을 확인합니다. Adobe Developer Console의 자격 증명에서 범위를 복사합니다. 지원 스레드에 자격 증명을 붙여넣지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">인증 또는 권한 오류가 발생했습니다.</td>
   <td>기술 계정의 제품 프로필, 해당 MCP 액세스 및 요청한 작업에 대한 기본 CJA 권한을 확인합니다. 권한을 변경한 후 Adobe MCP 권한 안내서가 지시하는 대로 다시 연결합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">도구 필드가 로드되지 않거나 선택한 도구를 더 이상 사용할 수 없습니다</td>
   <td>연결을 확인하고 모듈을 다시 연 다음 도구 선택을 새로 고칩니다.</td>
  </tr>
  <tr>
   <td role="rowheader">모듈이 Adobe Managed AI에 게이트웨이 URL 및 API 키가 필요하다는 오류를 반환합니다</td>
   <td>Fusion 관리자에게 Adobe Managed AI를 구성하도록 요청하거나 모듈에서 지원되는 LLM 키를 선택합니다. CJA 자격 증명이 아닙니다.</td>
  </tr>
  <tr>
   <td role="rowheader">응답은 친절하지만 CJA 결과는 없습니다</td>
   <td>감사 추적을 확인합니다. 요청에 필요한 도구만 선택합니다. 인사에는 CJA이 필요하지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">보고서가 성공하지만 0이 표시됩니다.</td>
   <td>CJA Workspace에서 동일한 데이터 보기, 지표, 필터 및 날짜를 비교합니다. 모든 데이터가 비어 있다고 가정하지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">여러 개의 데이터 보기가 나열되었지만 하나의 데이터 보기만 쿼리됩니다.</td>
   <td>각 데이터 보기를 확인하도록 프롬프트에 알리고 범위를 제한합니다. 감사 추적에서 각 도구 호출의 <code>dataViewId</code>을(를) 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">프롬프트가 실행되는 동안 토큰이 만료됩니다.</td>
   <td>다시 시도하기 전에 감사 추적을 확인하고 연결을 확인합니다. 모듈은 401 오류 발생 후 프롬프트를 자동으로 재생하지 않으며 이전 호출에 이미 기록된 데이터가 있을 수 있습니다.</td>
  </tr>
 </tbody>
</table>

## 제한 사항

* 모듈은 서버에서 도구 목록의 한 페이지를 읽습니다. 서버의 카탈로그에 페이지가 여러 개 있는 경우 이후 페이지의 도구가 표시되지 않을 수 있습니다.
* 도구 실행은 AI 공급자와 모델, 도구 스키마, 권한 및 데이터에 따라 다릅니다. 도구 호출 수, 시간 및 토큰 비용이 다릅니다.
* 쓰기 워크플로우는 자동으로 실행됩니다. Workfront Fusion은 일반 승인 단계 또는 롤백을 제공하지 않습니다.

