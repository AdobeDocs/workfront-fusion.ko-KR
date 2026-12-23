---
title: Adobe Journey Optimizer Mcp 모듈
description: Adobe Journey Optimizer MCP 모듈은 AI 모델과 사용자가 선택한 도구를 사용하여 자연어 프롬프트를 Adobe Journey Optimizer에 보냅니다.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Adobe Journey Optimizer Mcp 모듈

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

Adobe Workfront Fusion 시나리오에서는 Adobe Journey Optimizer MCP 모듈을 사용하여 자연어 프롬프트를 Adobe Journey Optimizer으로 보낼 수 있습니다. AI 모델은 명시적으로 선택한 Adobe Journey Optimizer 도구만 사용하여 요청을 수행합니다. 그런 다음 응답 및 실행 세부 정보를 시나리오의 이후 단계에 매핑할 수 있습니다.

커넥터가 하나의 모듈(**사용자 프롬프트 처리**)을 제공합니다. 각 Adobe Journey Optimizer 작업에 대해 별도의 모듈을 제공하지 않습니다. 사용할 수 있는 작업은 연결된 서비스가 제공하는 도구, 선택한 도구 및 연결 시 기술 계정의 권한에 따라 다릅니다.

다른 응용 프로그램의 MCP 서버에 연결하는 방법에 대한 자세한 내용은 [시나리오에 AI 프롬프트 추가](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md)를 참조하십시오.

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

Adobe Journey Optimizer MCP 모듈을 사용하려면 다음이 필요합니다.

* Adobe Developer Console의 Adobe Journey Optimizer OAuth 서버 간 자격 증명. 자격 증명의 클라이언트 ID, 클라이언트 암호 및 범위를 안전하게 제공할 수 있는 관리자는 자격 증명을 승인해야 합니다.
* 사용하려는 도구에 필요한 Adobe Journey Optimizer 제품 프로필, 역할, 샌드박스 및 작업 액세스 권한이 있는 해당 자격 증명에 대한 기술 계정입니다. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* 선택하는 도구에 필요한 샌드박스의 정확한 이름입니다.
* 별도의 AI 공급자 구성입니다. Fusion 관리자가 Adobe 관리 AI를 구성하거나 AI 공급자에 대한 LLM 키를 선택합니다. 자세한 내용은 [AI 공급자](#ai-provider)를 참조하십시오.
* 사용하는 AI 공급자에게 프롬프트, 도구 정보 및 결과를 전송하고 선택한 도구에서 수행하는 모든 작업을 실행하도록 조직의 승인.

자격 증명 만들기에 대한 자세한 내용은 다음을 참조하십시오.

* [Adobe Journey Optimizer 첫 번째 API 호출](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Adobe Journey Optimizer 인증 참조](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Adobe Journey Optimizer MCP를 Workfront Fusion에 연결 {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Adobe Journey Optimizer MCP 모듈 내에서 직접 Adobe Journey Optimizer에 대한 연결을 만들 수 있습니다.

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
      <td>Adobe Developer Console에서 Adobe Journey Optimizer OAuth 서버 간 자격 증명의 클라이언트 ID를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td>Adobe Developer Console에 Adobe Journey Optimizer OAuth 서버 간 자격 증명의 클라이언트 암호를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 범위]</td>
      <td>Adobe Developer Console에서 Adobe Journey Optimizer OAuth 서버 간 자격 증명에 대해 나열하는 정확한 범위를 입력합니다. 쉼표나 쉼표를 구분하는 공백은 그대로 유지합니다. 만든 범위, 다른 제품(예: Customer Journey Analytics)의 범위 또는 사용자 OAuth 범위(예: <code>openid</code> 및 <code>AdobeID</code>)를 입력하지 마십시오.</td>
     </tr>
    </tbody>
   </table>

1. 연결을 만들고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭하세요.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

이 연결은 브라우저 로그인을 사용하지 않습니다. 연결에 액세스 토큰 또는 새로 고침 토큰, 리디렉션 URI, 조직 ID, 사용자 지정 서버 주소 또는 샌드박스를 입력하지 않습니다. Workfront Fusion은 자격 증명을 사용하여 Adobe IMS에서 액세스 토큰을 가져온 다음, 필요한 경우 갱신합니다.

연결을 만들 때 Workfront Fusion은 토큰을 가져올 수 있는지, Adobe Journey Optimizer MCP 서비스로 세션을 시작할 수 있는지 확인합니다. Adobe Journey Optimizer 도구를 실행하거나 AI 공급자를 호출하지 않습니다. 연결에 성공해도 기술 계정에 특정 도구 또는 샌드박스를 사용할 수 있는 권한이 있는지 입증되지 않습니다.

>[!IMPORTANT]
>
>프롬프트, 샌드박스 이름 필드, 시나리오 입력 텍스트 또는 스크린샷에 클라이언트 암호, 액세스 토큰 또는 AI 공급자 키를 입력하지 마십시오.

서버 간 연결만 모듈의 **[!UICONTROL 연결]** 필드에 제공됩니다. 사용자 OAuth는 제공되지 않습니다.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Adobe Journey Optimizer MCP 모듈 및 해당 필드

Adobe Journey Optimizer MCP 모듈을 구성하면 Workfront Fusion에 아래 나열된 필드가 표시됩니다. 이와 함께 앱 또는 서비스의 액세스 수준과 같은 요인에 따라 추가적인 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

현재 Adobe Journey Optimizer MCP 커넥터에는 모듈이 하나뿐이다. Adobe Journey Optimizer이 제공하는 작업은 이 모듈이 사용하는 도구입니다. 별도의 모듈이 아닙니다.

### 사용자 프롬프트 처리

이 모듈은 자연어 프롬프트를 Adobe Journey Optimizer에 보내고 응답을 반환합니다. AI 모델은 사용자가 선택한 도구를 사용하여 요청을 수행합니다.

이 모듈은 대화형이 아닙니다. 실행 전에 작업을 승인하도록 요청하는 채팅처럼 작동하지 않습니다. 비즈니스 프로세스에 승인이 필요한 경우 사용자 프롬프트 모듈 처리 전에 시나리오에 승인을 빌드합니다.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td><p>Adobe Journey Optimizer 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Adobe Journey Optimizer MCP를 Workfront Fusion에 연결</a>을 참조하십시오.</p><p>연결을 선택하면 모듈이 도구 필드를 로드합니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 샌드박스 이름]</td>
   <td><p>선택 사항입니다. 프롬프트가 작동할 Adobe Journey Optimizer 샌드박스의 정확한 이름을 입력하거나 매핑합니다. 목록이 아닌 텍스트 필드입니다. 자세한 내용은 이 문서에서 <a href="#sandbox-name" class="MCXref xref">샌드박스 이름</a>을(를) 참조하십시오.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 읽기 전용 도구(서버 힌트)]</td>
   <td><p>Adobe Journey Optimizer MCP 서비스 레이블이 읽기 전용으로 설정되어 프롬프트가 사용할 수 있는 도구를 선택합니다. 사용할 수 있는 도구 수가 필드 레이블에 나타납니다. 모두 선택하려면 <b>[!UICONTROL 모두 선택]</b>을(를) 선택하십시오. 프롬프트에 필요한 도구만 선택합니다. 서비스의 읽기 전용 레이블은 힌트이며, 도구가 데이터를 변경할 수 없다는 보장은 아닙니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 쓰기 도구(서버 힌트)]</td>
   <td><p>항목을 만들거나 업데이트하는 데 사용할 수 있는 도구를 프롬프트에서 선택합니다. 사용할 수 있는 도구 수가 필드 레이블에 나타납니다. 원하는 작업에 필요하고 비즈니스 프로세스에서 권한을 부여한 경우에만 쓰기 도구를 선택합니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">알 수 없는 권한이 있는 [!UICONTROL 도구]</td>
   <td><p>이 필드는 Adobe Journey Optimizer MCP 서비스가 읽기 전용 또는 쓰기 도구로 레이블이 지정되지 않은 도구를 제공하는 경우에만 나타납니다. 도구를 선택하기 전에 각 도구를 개별적으로 검토하십시오. 이러한 도구가 읽기 전용이라고 가정하지 마십시오.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 프롬프트 입력]</td>
   <td><p>AI가 수행할 작업을 입력하거나 매핑합니다. 프롬프트는 비워둘 수 없습니다. 시작 및 끝의 공백이 제거되기 전에 계산되는 최대 10,000개의 JavaScript 문자열 단위일 수 있습니다. 일부 이모지를 포함하여 일부 문자는 두 단위로 계산됩니다. 정확한 작업, 작업에 필요한 컨텍스트 및 원하는 작업을 기술합니다.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM 키] <i>(선택 사항, 고급)</i></td>
   <td>
    <p>AI 공급자에 대한 키를 선택합니다. 이 필드를 비워 두면 모듈은 Fusion 관리자가 구성해야 하는 Adobe 관리 AI를 사용합니다. 자세한 내용은 이 문서에서 <a href="#ai-provider" class="MCXref xref">AI 공급자</a>를 참조하십시오.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### 도구 선택 {#tool-selection}

* AI 모델은 사용자가 선택한 도구만 사용할 수 있습니다. 도구 없음을 선택하면 모델에 도구가 없습니다. 모든 도구를 허용한다는 의미는 아니다.
* 프롬프트에서 도구를 언급해도 도구가 활성화되지 않습니다.
* 연결을 선택하면 모듈은 연결된 서비스에서 도구 목록을 읽습니다. 표시되는 도구는 변경될 수 있습니다. 선택한 도구를 더 이상 사용할 수 없거나 다른 그룹으로 이동한 경우 모듈을 다시 열고 도구를 다시 선택합니다.
* 읽기 전용, 쓰기 및 알 수 없음 그룹은 서비스의 레이블을 반영합니다. 권한 부여 결정이 아닙니다. 읽기 전용 그룹의 도구는 무해한 것으로 입증되지 않았습니다.
* 프롬프트는 작업을 수행할 수 있는 도구를 선택한 경우에만 작업을 생성, 업데이트, 게시, 활성화, 실행 또는 삭제하는 등의 작업을 요청할 수 있습니다. 모듈이 작업 전에 확인을 요청하지 않습니다. 다른 승인 단계 없이 시나리오 중에 허용된 도구를 실행할 수 있습니다.
* 모든 도구를 선택하지 마십시오. 프롬프트에 필요한 가장 작은 세트를 선택합니다.
* 도구를 선택하지 않아도 모듈은 여전히 연결을 확인하고 AI 공급자를 호출합니다. 무료 연결 테스트가 아니며 AI 공급자가 요금을 부과할 수 있습니다.

### 샌드박스 이름 {#sandbox-name}

**[!UICONTROL 샌드박스 이름]** 필드에 단일 샌드박스가 작동하라는 메시지가 표시됩니다.

| 상황 | 모듈의 기능 |
| --- | --- |
| 샌드박스 이름을 입력합니다. | Workfront Fusion은 각 요청이 포함된 샌드박스 이름을 Adobe Journey Optimizer MCP 서비스로 전송하고 AI 모델에 이 이름이 필요한 도구의 샌드박스 인수에 해당 이름을 사용하도록 안내합니다. |
| 필드를 비워 둡니다. | Workfront Fusion에서 샌드박스 이름을 전송하지 않습니다. AI 모델은 도구에 샌드박스 이름이 필요할 때 프롬프트에서 제공하는 정확한 샌드박스 이름을 사용합니다. |
| 도구에는 샌드박스가 필요하며 아무것도 제공되지 않거나 이름이 명확하지 않습니다 | AI 모델은 해당 도구를 호출하지 않으며, 응답은 정확한 샌드박스 이름을 묻습니다. 모듈이 회신을 기다리지 않습니다. 필드 또는 프롬프트에 샌드박스 이름을 추가한 다음 시나리오를 다시 실행합니다. |
| 필드와 프롬프트는 다른 샌드박스의 이름을 지정합니다 | AI 모델은 필드에서 샌드박스 이름을 유지하라는 메시지를 받습니다. 이와 같은 충돌을 피하십시오. |

다음 사항에 유의하십시오.

* 제목이나 ID가 아닌 정확한 샌드박스 이름을 입력합니다. 이름은 최대 256자까지 지정할 수 있으며, 이 경우 시작 부분과 끝 부분의 공백을 제거할 수 있습니다. 인쇄 가능한 ASCII 문자만 포함할 수 있습니다. 탭, 줄 바꿈 및 기타 제어 문자는 허용되지 않습니다.
* 필드에 샌드박스 이름을 두 개 이상 입력하지 마십시오. 두 개 이상의 샌드박스로 작업하려면 필드를 비워 두고 선택한 도구가 지원하는 경우 프롬프트에서 각 샌드박스의 이름을 지정합니다.
* 샌드박스 이름을 변경한 후 도구 선택을 확인합니다.
* 샌드박스 이름을 입력한다고 해서 기술 계정에 해당 샌드박스를 사용할 수 있는 권한이 부여되는 것은 아니며, AI 모델이 모든 도구 호출에서 이름을 올바르게 사용한다고 보장하지는 않습니다. 응답 세부 정보에 사용된 도구 호출의 인수를 확인합니다.
* 이전 버전의 연결 또는 모듈에 입력한 샌드박스 이름은 무시됩니다.

### AI 공급자 {#ai-provider}

모듈이 사용하는 AI 공급자는 Adobe Journey Optimizer 자격 증명과 별개입니다. 클라이언트 ID, 클라이언트 암호 및 범위는 AI 공급자를 통해 인증되지 않으며 LLM 키는 기술 계정에 권한을 부여하지 않습니다. AI 공급자가 구성되지 않은 경우 모듈이 오류를 반환합니다. 프롬프트를 처리하면 AI 공급자로부터 요금이 발생할 수 있습니다.

* **Adobe 관리 AI:** **[!UICONTROL LLM 키]** 필드를 비워 두면 모듈에서 이 공급자를 사용합니다. Fusion 관리자가 구성합니다. 관리자가 Adobe Managed AI를 구성하지 않은 경우 빈 LLM 키가 작동하지 않습니다.
* **OpenAI 또는 Anthropic:** 공급자와 해당 API 키가 포함된 LLM 키를 선택합니다.
* **Amazon Bedrock:** 지역, 액세스 키 ID 및 비밀 액세스 키가 포함된 LLM 키를 선택합니다.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### 모듈 출력

모듈이 **[!UICONTROL Data]** 컬렉션에 결과를 반환합니다.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>AI 모델의 답변 텍스트입니다. 텍스트 대답은 설명하는 작업이 성공했음을 증명하지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>실행 기록: 세션 ID, 원래 프롬프트, 시작 시간, 종료 시간, 총 기간, 상태, 최종 응답, 도구 호출 및 총, 성공 및 실패한 도구 호출 카운트.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>각 도구 호출에 대해 ID, 도구 이름, 클라이언트 이름, 인수, 시작 시간, 종료 시간, 지속 시간, 성공 여부, 시퀀스 순서 및 출력 1개 항목. 이 항목을 사용하여 실행된 도구와 사용된 인수를 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>총 도구 호출, 성공한 호출, 실패한 호출, 처리 시간 및 상태로 압축된 실행입니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>선택 사항입니다. Workfront Fusion이 관찰한 AI 모델 사용 현황: 상태, 모델 요청 수, 사용 정보가 포함된 요청, 입력 토큰, 출력 토큰, 총 토큰, 캐시 읽기 및 쓰기 입력 토큰. 송장이 아니며 Adobe Journey Optimizer의 사용도 포함되지 않습니다. 값이 누락되었다는 것은 사용량이 보고되지 않았음을 의미합니다. 값 0은 보고된 값입니다.</td>
  </tr>
 </tbody>
</table>

실행이 실패하면 모듈은 위의 출력 대신 오류를 반환할 수 있습니다. 응답에 의존하기 전에 개별 도구 출력, 오류 메시지 및 상태를 확인하십시오.

프롬프트, 매핑된 값, 도구 인수 및 결과에 중요한 정보가 포함될 수 있습니다. 프롬프트 또는 예제에 실제 고객 레코드 또는 자격 증명을 포함하지 마십시오.

## 예

다음 프롬프트는 예제일 뿐입니다. 모든 자리 표시자를 사용할 권한이 있는 실제 값으로 바꿉니다. 예제를 사용하기 전에 모듈을 열고 선택한 각 도구의 실제 이름과 인수를 확인합니다. 예제에 의존하여 도구를 선택하지 마십시오.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### 제한된 수의 항목 검색

1. **[!UICONTROL 샌드박스 이름]** 필드에서 샌드박스 이름을 선택합니다. 예를 들어 `<EXACT_SANDBOX_NAME>`을(를) 입력합니다.
1. 여정을 나열하는 검토된 Adobe Journey Optimizer 도구인 도구를 한 개만 선택합니다.
1. **[!UICONTROL 프롬프트 입력]** 필드에 다음을 입력합니다.

   > 선택한 목록 도구만 사용하여 최대 5개의 여정 레코드를 검색하고, 실제로 반환되는 식별자 및 필드를 요약합니다. 아무것도 작성, 업데이트, 게시, 활성화, 실행 또는 삭제하지 마십시오. 도구에서 이 작업을 수행할 수 없거나 필요한 입력이 누락된 경우 호출하지 말고 제한 사항을 설명하십시오. 레코드를 인벤터리하는 대신 액세스 오류를 보고합니다.

레코드 5개 한도와 아무것도 변경하지 말라는 지시는 AI 모델에 대한 지시입니다. Workfront Fusion에서 적용되지 않습니다. 도구로 수행할 수 있는 작업은 도구 및 기술 계정의 권한에 따라 다릅니다.

### 프롬프트에서 샌드박스 제공

**[!UICONTROL 샌드박스 이름]** 필드를 비워 두고 프롬프트에 샌드박스 이름을 지정하십시오.

> 샌드박스 `<EXACT_SANDBOX_NAME>`에서 선택한 목록 도구만 사용하여 최대 5개의 여정 레코드를 검색하고, 실제로 반환되는 식별자 및 필드를 요약합니다. 아무것도 변경하지 마십시오.

필드에 샌드박스 이름이 없으면 Workfront Fusion에서 샌드박스 이름을 전송하지 않습니다. 일부 도구는 더 많은 요청 컨텍스트를 필요로 할 수 있으므로 이 접근 방식은 모든 도구에 작동하지 않습니다.

### Adobe Journey Optimizer 데이터를 사용하지 않고 텍스트 설명

도구 없음을 선택하고 다음을 입력합니다.

> 이 여정 계획 메모를 세 개의 글머리 기호로 설명하십시오. `<NON-SENSITIVE_TEXT>`. 여기에 제공된 텍스트만 사용하십시오. Adobe Journey Optimizer 데이터를 검색하거나 수정하지 마십시오.

모듈은 여전히 AI 공급자를 사용하므로 비용이 발생할 수 있습니다. 이 예에서는 Adobe Journey Optimizer에 대한 액세스를 표시하지 않습니다.

## 문제 해결

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">모듈 또는 서버 간 연결을 사용할 수 없습니다.</td>
   <td>해당 환경에서 커넥터를 아직 사용하지 못할 수 있습니다. Fusion 관리자에게 문의하십시오. 모듈을 다시 열고 연결을 다시 선택하여 필드를 다시 로드합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">토큰 요청이 실패하여 연결을 만들 수 없습니다.</td>
   <td>관리자에게 요청하여 클라이언트 ID, 클라이언트 암호 및 Adobe Developer Console에서 Adobe Journey Optimizer 자격 증명에 대해 나열하는 정확한 범위를 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">토큰 요청이 작동하지만 연결 확인에 실패합니다</td>
   <td>토큰만으로는 충분하지 않습니다. 관리자에게 Adobe Journey Optimizer MCP 서비스에 대한 네트워크 액세스 권한과 기술 계정의 Adobe Journey Optimizer 권한을 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">도구 필드가 로드되지 않음</td>
   <td>도구 필드는 연결이 확인되고 모듈이 사용 가능한 도구를 찾은 후에만 로드됩니다. 연결 및 표시되는 오류 메시지를 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">샌드박스 이름이 잘못되었다는 오류 표시</td>
   <td>제목이나 ID가 아닌 정확한 샌드박스 이름을 입력합니다. 인쇄 가능한 ASCII 문자만 사용하며, 탭이나 줄 바꿈이 없고 256자 이하여야 합니다. 이름을 하나만 입력하고 텍스트인 값을 매핑합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">응답이 샌드박스 또는 기타 누락된 입력에 대해 요청합니다</td>
   <td>필드 또는 프롬프트에 정확한 샌드박스 이름 또는 기타 누락된 입력을 추가한 다음 시나리오를 다시 실행합니다. 실행 중에 모듈이 회신을 기다릴 수 없습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">선택한 도구를 더 이상 사용할 수 없다는 오류 메시지</td>
   <td>모듈을 다시 열고 현재 도구 목록을 확인한 다음 원하는 도구를 다시 선택합니다. 모듈은 다른 도구를 선택하지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">이 서비스는 HTTP 401 또는 403을 반환합니다</td>
   <td>Adobe Journey Optimizer 관리자에게 기술 계정의 권한 부여와 요청 컨텍스트를 확인하십시오. 이러한 오류만으로는 누락된 역할, 샌드박스의 존재 여부 또는 다른 범위나 샌드박스 이름으로 문제가 해결되는지 여부가 표시되지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">AI 구성이 누락되었다는 오류 표시</td>
   <td>AI 공급자에 대한 LLM 키를 구성하거나 Fusion 관리자에게 Adobe Managed AI를 구성하도록 요청하십시오. Adobe Journey Optimizer 자격 증명은 AI 공급자 자격 증명이 아닙니다.</td>
  </tr>
  <tr>
   <td role="rowheader">출력에 도구 호출이 없습니다.</td>
   <td>도구를 선택했는지 확인합니다. 없음 을 선택한 경우 모델에 도구가 없습니다. 예를 들어 필요한 컨텍스트가 누락되었기 때문에 모델은 도구를 호출하지 않기로 결정했을 수도 있습니다. 도구 호출이 없는 응답에는 라이브 Adobe Journey Optimizer 데이터가 포함되지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">실행이 처리 실패를 보고합니다.</td>
   <td>시나리오를 다시 실행하기 전에 상태 및 도구 출력을 검토하십시오. 모듈이 자체적으로 다시 시도되지 않으며 오류 이전에 작업이 이미 실행되었을 수 있습니다. 선택한 도구가 데이터를 변경할 수 있는 경우 확인하지 않고 시나리오를 다시 실행하지 마십시오.</td>
  </tr>
 </tbody>
</table>

## 제한 사항

* 모듈은 연결된 서비스에서 도구 목록의 한 페이지만 읽습니다. 서비스가 도구 목록을 여러 페이지로 분할하면 일부 도구가 표시되지 않을 수 있습니다.
* 결과는 AI 모델에 의해 생성됩니다. 모듈은 모델이 도구 또는 인수를 올바르게 사용하는지 또는 프롬프트에서 설명하는 제한 내에 있는지 보장하지 않습니다.
* 모듈은 읽기 전용 동작을 보장하거나, 모든 도구 호출의 샌드박스 인수를 적용하거나, 권한을 무시하지 않습니다.
