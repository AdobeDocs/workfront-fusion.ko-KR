---
title: Adobe Firefly Creative 프로덕션 MCP 모듈
description: Adobe Firefly Creative 프로덕션 MCP 모듈을 사용하면 Workfront Fusion 시나리오에서 자연어 프롬프트를 보내고 AI 모델이 선택한 Firefly Creative 프로덕션 도구를 사용하도록 할 수 있습니다.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: ee2719b9b3452b9203f2d0f4a550c87ff8a3b433
workflow-type: tm+mt
source-wordcount: '2087'
ht-degree: 5%
---
# Adobe Firefly Creative 프로덕션 MCP 모듈

Adobe Workfront Fusion의 Adobe Firefly Creative 프로덕션 MCP 커넥터를 사용하여 Firefly Creative 프로덕션 도구로 자연어 요청을 처리합니다.

커넥터는 연결된 Firefly 모델 컨텍스트 프로토콜(MCP) 서버를 통해 사용할 수 있는 도구를 검색합니다. 모듈에서 요청에 사용할 수 있는 도구를 선택합니다. Adobe 계정에서 사용할 수 있는 도구 및 모듈에서 선택한 도구에 따라 요청은 다음을 수행할 수 있습니다.

* 워크플로우 및 작업을 살펴봅니다.
* 워크플로우를 구성하고 확인합니다.
* 실행을 제출하고 진행 상황을 확인합니다.
* 출력 URL 검색.
* 서버의 도구에서 지원하는 경우 편집 가능한 워크플로 초안을 저장합니다.

이 커넥터는 Firefly Creative 프로덕션을 타깃팅합니다. Firefly 보드 커넥터가 아니며 모든 Creative Cloud 애플리케이션에 대한 일반 커넥터가 아닙니다.

Fusion 시나리오의 MCP에 대한 자세한 내용은 [시나리오에 AI 프롬프트 추가](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md)를 참조하십시오.

<!-- BECKY CHECK ME: The request asks you to confirm the customer-facing name of the connector, its beta or release status, its availability, its access requirements, and screenshots with the product and engineering owners before publication. Confirm each item, and add a beta note at the top of the article if the connector is released as a beta. -->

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
   <p>이 문서의 <a href="#prerequisites">사전 요구 사항</a>에 설명된 대로 Adobe Firefly Creative 프로덕션 액세스 권한도 있어야 합니다.</p>
   </td> 
  </tr>
 </tbody> 
</table>

이 테이블의 정보에 대한 자세한 내용은 [설명서의 액세스 요구 사항](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

Adobe Firefly Creative 프로덕션 MCP 모듈을 사용하기 전에 다음 사항이 있어야 합니다.

* 이 커넥터가 활성화된 환경에서 Adobe Workfront Fusion에 액세스
* 요청한 작업에 필요한 Firefly Creative 프로덕션 액세스 및 권한이 있는 Adobe 계정입니다.
* 워크플로우를 실행하는 데 필요한 크레딧 또는 권한입니다.
* Fusion 관리자가 구성한 Adobe Managed AI 액세스 또는 모듈의 고급 설정에서 선택한 지원되는 LLM 키입니다.

Firefly 인증 및 LLM 자격 증명은 서로 다른 용도로 사용됩니다. LLM 키를 선택하면 Firefly 도구에 대한 액세스 권한이 부여되지 않습니다.

## Adobe Firefly Creative Production MCP를 Workfront Fusion에 연결

1. 시나리오에 **[!UICONTROL Adobe Firefly Creative 프로덕션 MCP]** > **[!UICONTROL 사용자 프롬프트 처리]**&#x200B;를 추가합니다.
1. **[!UICONTROL 연결]** 필드 옆에 있는 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.
1. **[!UICONTROL 연결 만들기]** 창에서 다음 필드를 채웁니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
      <tr>
        <td role="rowheader">연결 이름</td>
        <td>
          <p>이 연결의 이름을 입력합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">환경</td>
        <td>
          <p>프로덕션 환경에 연결할지 아니면 비프로덕션 환경에 연결할지 선택합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">유형</td>
        <td>
          <p>서비스 계정에 연결할지 개인 계정에 연결할지 선택합니다.</p>
        </td>
      </tr>
    </tbody>
   </table>

1. **[!UICONTROL 계속]**&#x200B;을 클릭합니다.
1. 인증 흐름을 따라 적절한 Adobe 계정으로 로그인하고 액세스 권한을 부여합니다.
1. 모듈로 돌아가서 연결을 위해 로드된 도구를 검토합니다.

Workfront Fusion은 OAuth 클라이언트 등록 및 토큰 관리를 처리합니다. 액세스 토큰, 클라이언트 ID, 클라이언트 암호 또는 API 키를 입력하지 않습니다. 연결하려면 먼저 관리자가 이 흐름에 대한 설정을 완료해야 합니다.

인증에 실패하거나 예상하는 도구가 표시되지 않으면 관리자에게 액세스 및 환경 구성을 확인하십시오.

<!-- BECKY CHECK ME: The Environment and Type fields are described the same way as in the Adobe Fusion MCP connection. The screenshot shows only the selected values (Production and Service account). Confirm the available options for each field, and whether a personal account is supported. -->

## Adobe Firefly Creative Production MCP 모듈 및 필드

### 사용자 프롬프트 처리

이 작업 모듈은 사용자가 허용하는 선택한 LLM 및 Firefly Creative 프로덕션 도구로 프롬프트를 처리합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL LLM 키] <i>(선택 사항, 고급)</i></td> 
   <td> <p>Fusion 관리자가 구성한 Adobe 관리 AI를 사용하려면 이 필드를 비워 둡니다. 대신 자체 키를 사용하려면 기존 OpenAI, Anthropic 또는 Amazon Bedrock 키를 선택하거나 <b>[!UICONTROL 추가]</b>을(를) 클릭하여 만드십시오.</p><p>Firefly 로그인은 LLM 자격 증명과 별개입니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 연결]</td> 
   <td> <p>모듈이 도구를 검색하고 호출하는 데 사용하는 Adobe Firefly Creative 프로덕션 연결입니다. 지침은 이 문서의 <a href="#connect-adobe-firefly-creative-production-mcp-to-workfront-fusion" class="MCXref xref">Adobe Firefly Creative Production MCP를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 읽기 전용 도구] <i>(선택 사항)</i></td> 
   <td> <p>서버가 읽기 전용으로 식별하는 도구를 선택합니다. 현재 나열된 모든 도구를 선택하려면 <b>모두 선택</b>을 선택하십시오.</p><p>나열된 도구 수가 필드의 레이블에 나타납니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 쓰기/삭제 도구] <i>(선택 사항)</i></td> 
   <td> <p>서버가 읽기 전용으로 식별하지 않는 도구를 선택합니다. 이러한 작업은 데이터를 변경하거나 워크플로우를 실행할 수 있습니다. 현재 나열된 모든 도구를 선택하려면 <b>모두 선택</b>을 선택하십시오.</p><p>나열된 도구 수가 필드의 레이블에 나타납니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 기타 도구(알 수 없는 권한)] <i>(선택 사항)</i></td> 
   <td> <p>인식된 읽기 전용 주석이 없는 도구를 선택합니다. 이 필드는 이러한 도구를 사용할 수 있는 경우에만 나타납니다. 활성화하기 전에 이러한 도구의 동작 방식을 검토하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 프롬프트 입력]</td> 
   <td> <p>원하는 워크플로우 검색, 구성 또는 실행을 설명합니다. 최대 길이는 10,000개의 JavaScript 문자열 단위입니다. 많은 이모지를 포함하여 일부 문자는 두 단위로 계산됩니다.</p><p>필요한 경우 실행 또는 게시를 명시적으로 요청합니다. 워크플로우를 실행하면 크레딧이 소모될 수 있습니다. 비동기 실행은 실행이 완료되기 전에 배치 ID를 반환할 수 있습니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

**[!UICONTROL 고급 설정 표시]**&#x200B;를 선택하면 **[!UICONTROL LLM 키]** 필드가 나타납니다.

<!-- BECKY CHECK ME: The screenshot does not show the Other tools (unknown permissions) field, because it appears only when the server returns tools without a read-only annotation. Confirm its label, and confirm the order of the fields. Also confirm that the tool lists are not required. -->

도구 목록은 서버의 가용성 및 계정의 액세스에 따라 다릅니다. 도구 수가 각 선택기의 레이블에 표시됩니다.

#### 모듈에서 사용할 수 있는 도구 선택

* 모듈은 사용자가 선택한 도구만 사용할 수 있습니다.
* 범주를 비워 두면 모듈은 해당 범주의 도구를 사용할 수 없습니다.
* 모든 범주를 비워 두면 모듈은 도구 없이 프롬프트를 처리합니다. 모든 도구에 액세스할 수 있는 것은 아닙니다.
* **[!UICONTROL 모두 선택]**&#x200B;은(는) 현재 해당 범주에 나열된 모든 도구를 선택합니다. 나중에 추가되는 도구는 자동으로 포함되지 않습니다.
* 선택한 도구를 사용할 수 없게 되거나 다른 카테고리로 이동하면 모듈을 다시 열고 선택 내용을 검토합니다.

>[!NOTE]
>
>서버의 주석은 도구를 분류하는 데 도움이 되지만 권한을 보장하지는 않습니다. 시나리오에 필요한 도구만 활성화합니다.

#### 출력

모듈이 **[!UICONTROL Data]** 아래에 다음 정보를 반환합니다. 시나리오의 후속 모듈에 매핑할 수 있습니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[[!UICONTROL 응답]](<code>data.response</code>)</td> 
   <td> <p>최종 텍스트 응답. 콘텐츠는 프롬프트 및 도구 결과에 따라 다릅니다. URL 또는 구조화된 JSON은 아닙니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[[!UICONTROL 감사 추적]](<code>data.auditTrail</code>)</td> 
   <td> <p>프롬프트 처리 방법 및 도구 호출(인수, 결과, 타이밍 및 성공 정보 등)에 대한 세부 정보. 조직의 데이터 처리 요구 사항에 따라 이러한 세부 정보를 처리합니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[[!UICONTROL 요약]](<code>data.summary</code>)</td> 
   <td> <p>도구 호출 수, 처리 시간 및 실행 상태입니다. <code>partial_success</code> 결과를 포함하여 응답 및 감사 추적과 함께 요약을 검토합니다.</p> </td> 
  </tr> 
  <tr> 
   <td>[[!UICONTROL LLM 사용]](<code>data.usage</code>)</td> 
   <td> <p>선택 사항입니다. 관찰된 LLM 응답의 총 토큰 사용량입니다. Fusion에서 확인할 수 없는 Firefly 서버 내의 공급자 청구, Firefly 크레딧 사용량 또는 LLM 활동이 아닙니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### LLM 사용 필드

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td><code>status</code></td> 
   <td> <p>다음 중 하나:</p><ul><li><code>complete</code>: 관찰된 모든 요청은 모든 기본 토큰 수의 적용을 받습니다.</li><li><code>partial</code>: 일부 사용 정보가 누락되었습니다.</li><li><code>unavailable</code>: 요청이 관찰되었지만 사용 가능한 사용이 보고되지 않았습니다.</li><li><code>not_applicable</code>: LLM 요청이 관찰되지 않았습니다.</li></ul> </td> 
  </tr> 
  <tr> 
   <td><code>llmRequests</code></td> 
   <td> <p>런타임에서 관찰한 LLM 요청 수입니다.</p> </td> 
  </tr> 
  <tr> 
   <td><code>requestsWithUsage</code></td> 
   <td> <p>사용 가능한 토큰 사용 정보가 있는 관찰된 요청 수입니다.</p> </td> 
  </tr> 
  <tr> 
   <td><code>inputTokens</code>, <code>outputTokens</code>, <code>totalTokens</code></td> 
   <td> <p>합계가 계산됩니다. 관찰된 요청이 해당 카운트를 보고하지 않거나 관찰된 요청이 없는 경우 각 카운트는 <code>null</code>입니다. 보고된 0은 0입니다.</p> </td> 
  </tr> 
  <tr> 
   <td><code>cacheReadInputTokens</code>, <code>cacheWriteInputTokens</code></td> 
   <td> <p>캐시된 토큰에 대한 선택적 카운트입니다. 이 필드는 숫자가 보고된 요청이 없는 경우 생략됩니다. 일부 요청만 숫자를 보고하는 경우에는 <code>null</code>이고, 모든 요청이 숫자를 보고하는 경우에만 숫자입니다. 이러한 카운트를 합계에 추가하지 마십시오.</p> </td> 
  </tr> 
 </tbody> 
</table>

캐시 필드가 `null`인 동안 기본 사용 상태는 `complete`일 수 있습니다. 사용 상태는 실행 상태와 독립적입니다. 런타임에서 사용 정보를 제공하지 않으면 사용 컬렉션이 0으로 표시되지 않고 없습니다.

## 모듈 실행 방법

* **일부 작업은 비동기적입니다.** 출력을 사용하려면 요청에 배치 ID가 반환될 수 있습니다. 더 긴 작업의 경우 별도의 실행을 사용하여 요청을 제출하고 나중에 상태를 확인한 다음, 둘 사이에 배치 ID를 저장하십시오. 이 디자인에 대해 URL만 포함된 응답을 사용하지 마십시오.
* **오류가 모듈 오류를 생성합니다.** 인증, 유효성 검사 및 실패한 런타임 처리로 인해 출력 번들 대신 모듈 오류가 발생할 수 있습니다. Fusion 오류 처리 경로를 사용합니다.
* **응답이 성공을 증명하지 않습니다.** 모듈은 일부 작업이 실패한 경우에도 응답을 반환할 수 있습니다. 응답을 사용하기 전에 요약, 감사 추적 및 도구 결과를 검토하십시오.
* **출력 URL이 다운로드된 파일이 아닙니다.** 커넥터가 이진 파일이 아닌 텍스트 및 도구 결과를 반환합니다. 파일을 Fusion으로 가져오려면 URL을 다운로드하는 HTTP 모듈을 추가합니다.
* **워크플로를 실행하면 크레딧을 사용할 수 있습니다.** 이미지 생성 및 워크플로우 실행에서 크레딧을 사용할 수 있습니다. 계정에 적용되는 사용 및 권한을 확인합니다. LLM 토큰 사용이 Firefly 청구 또는 신용 보고서가 아닙니다.
* **프롬프트 지침은 한 번 실행을 보장하지 않습니다.** 한 배치만 제출하는 것과 같은 프롬프트의 지침은 요청이 정확히 한 번만 처리됨을 보장하지는 않습니다. 시나리오에서 다시 시도 및 중복 요청을 제어합니다.
* **처리에 제한이 있습니다.** 처리에는 시나리오의 실행 제한 외에 도구, 반복 및 출력 길이 제한이 있습니다. 모듈이 제한 없이 폴링한다고 가정하지 마십시오.

## 예

### 실행하지 않고 워크플로우 검색

워크플로우를 검색해야 하는 읽기 전용 도구를 선택한 다음 다음과 같은 메시지를 입력합니다.

```text
List the Firefly Creative Production workflows available to my account.
Summarize what each workflow does and what inputs it requires.
Do not create, modify, submit, or publish anything.
```

### 이미지 1개 요청

워크플로우를 작성하거나 선택하고, 유효성을 검사하고, 제출하고, 진행 상황을 확인하고, 출력을 검색해야 하는 도구를 선택합니다. 도구 이름과 사용 가능 여부는 다를 수 있습니다. 그런 다음 다음과 같은 프롬프트를 입력합니다.

```text
Generate one photorealistic image of a black dog on a sunny windowsill.
Submit one generation batch only and check that same batch for completion
within the available execution limits. Do not publish or submit another
generation.

On success, return only the actual downloadable image URL as plain text,
without Markdown, quotes, labels, or explanation. Never invent a URL or
return a workflow or status-page URL instead.

If the run fails or times out, report the failure honestly instead of
returning a URL. Do not generate another image to recover.
```

### Workfront 작업 업데이트에서 이미지 생성

이 예제에서는 `/firefly `(으)로 시작하는 작업 업데이트를 통해 이미지 생성을 트리거합니다. Fusion은 결과를 다운로드하여 작업에 업로드하고 완료 업데이트를 추가합니다.

시나리오에서는 다음 흐름을 사용합니다. Workfront 작업 업데이트 > 명령 필터 > 작업 읽기 > Firefly MCP > HTTP 다운로드 > Workfront 문서 업로드 > 완료 업데이트.

1. 시나리오에 **[!UICONTROL Workfront]** > **[!UICONTROL 이벤트 보기]**&#x200B;를 추가합니다. **[!UICONTROL 참고]** 레코드 종류, **[!UICONTROL 새 상태]** 이벤트 및 **[!UICONTROL 새 레코드만]**&#x200B;에 대해 구성합니다.
1. `newState.noteText`이(가) `/firefly `(으)로 시작되어야 하고 `newState.taskID`이(가) 비어 있지 않아야 하는 필터를 추가합니다.
1. `newState.taskID`을(를) 사용하여 작업을 읽는 모듈을 추가합니다.
1. **[!UICONTROL Adobe Firefly Creative 프로덕션 MCP]** > **[!UICONTROL 사용자 프롬프트 처리]** 모듈을 추가합니다. Firefly에 필요한 요청 및 작업 컨텍스트를 전달합니다. 매핑된 텍스트를 시나리오의 규칙을 변경할 수 있는 권한이 아닌 요청의 콘텐츠로 처리합니다.
1. Firefly 결과를 검사합니다. 생성이 성공하고 응답이 다운로드 가능한 이미지에 대해 유효하고 허용된 URL인 경우에만 계속합니다.
1. 파일을 다운로드하는 HTTP 모듈을 추가합니다. Workfront 자격 증명을 자산 호스트로 보내지 마십시오. 예상 호스트, 콘텐츠 유형 및 크기를 확인합니다.
1. 원본 `newState.taskID`을(를) 사용하여 다운로드한 파일 이름과 이진 데이터를 작업에 업로드하는 모듈을 추가합니다.
1. 업로드가 성공하면 작업에 완료 업데이트를 만드는 모듈을 추가합니다. 필터가 일치하므로 `/firefly`(으)로 업데이트를 시작하지 마십시오.

예를 들어 사용자가 작업에 다음 업데이트를 추가합니다.

```text
/firefly Generate one photorealistic image of a black dog on a sunny windowsill.
```

그런 다음 요청자는 작업의 문서 영역에서 업로드된 초안을 검토할 수 있습니다. 게시하기 전에 이미지를 검토해야 합니다.

프로덕션의 경우, 동시 실행에 작동하는 중복 보호와 함께 원래 노트의 ID를 사용하여 각 요청을 예약합니다. 제출된 배치의 ID를 저장하면 재시도 또는 시간 초과가 다른 생성을 제출하는 대신 상태 검사를 다시 시작합니다.

<!-- BECKY CHECK ME: The example scenario is from the request's draft. Confirm the module names and field labels (Watch Events, Note, New state, New Record Only, and the task, document upload, and update modules) against the current Workfront connector, and add a screenshot of the scenario if one is available. -->

## 문제 해결

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">워크플로우가 아직 실행 중입니다.</td> 
   <td> <p>일부 크리에이티브 작업은 비동기적입니다. 더 긴 작업의 경우 한 번의 실행으로 요청을 제출하고 나중에 실행에서 상태를 확인합니다. 실행 사이에 배치 ID를 저장합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">모듈에서 오류를 보고합니다</td> 
   <td> <p>인증, 유효성 검사 및 실패한 런타임 처리로 인해 모듈 오류가 발생할 수 있습니다. Fusion 오류 처리 경로를 시나리오에 추가합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">모듈이 응답을 반환하지만 일부 작업이 실패했습니다.</td> 
   <td> <p>요약, 감사 추적 및 도구 결과를 검토합니다. 응답만으로는 이미지가 생성되었거나 업로드되었음을 알 수 없습니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Fusion에는 URL이 있지만 파일이 없습니다</td> 
   <td> <p>커넥터가 파일을 다운로드하지 않습니다. URL을 다운로드하는 HTTP 모듈을 추가합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">선택한 도구를 사용할 수 없습니다.</td> 
   <td> <p>모듈을 열고 사용 가능한 도구를 새로 고치고 선택 내용을 업데이트합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">워크플로우가 두 개 이상의 모듈을 실행하는 데 오래 걸립니다.</td> 
   <td> <p>처리에는 시나리오의 실행 제한 외에 도구, 반복 및 출력 길이 제한이 있습니다. 작업을 여러 실행으로 분할하고 배치 ID를 저장합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>
