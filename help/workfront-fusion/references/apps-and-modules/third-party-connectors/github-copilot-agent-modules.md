---
title: GitHub Copilot 에이전트 모듈
description: Adobe Workfront Fusion 시나리오에서는 텍스트 프롬프트를 GitHub Copilot으로 전송하고 해당 응답을 시나리오에서 사용할 수 있을 뿐만 아니라 여러 타사 애플리케이션 및 서비스에 연결할 수 있습니다.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 10%
---
# [!DNL GitHub Copilot Agent] 모듈

Adobe Workfront Fusion의 [!DNL GitHub Copilot Agent]을(를) 사용하여 텍스트 프롬프트를 [!DNL GitHub Copilot]&#x200B;(으)로 보내고 해당 응답을 시나리오에서 사용합니다. 앱은 [!DNL GitHub] 계정을 통해 연결되며 사용 가능한 모델 및 액세스는 해당 계정의 [!DNL Copilot] 자격 조건 및 [!DNL GitHub] 정책에 따라 다릅니다.

시나리오 만드는 방법에 대한 지침은 [시나리오 만들기: 문서 색인](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)의 문서를 참조하십시오.

모듈에 대한 자세한 내용은 [모듈: 문서 색인](/help/workfront-fusion/references/modules/modules-toc.md)의 문서를 참조하십시오.

>[!NOTE]
>
>[!DNL GitHub Copilot Agent] 커넥터가 현재 베타 버전입니다.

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

* Workfront Fusion에 대한 액세스 권한과 사용할 시나리오 및 연결을 구성할 수 있는 권한이 있어야 합니다.
* 연결에서 사용하는 [!DNL GitHub] 계정에는 적절한 [!DNL GitHub Copilot] 액세스 권한이 있어야 합니다.
* **GitHub에서 시작** 실행 모드를 사용하려면 [!DNL GitHub] 계정에 선택한 저장소에 대한 액세스 권한과 GitHub 호스팅 에이전트 실행을 사용할 수 있는 권한이 있어야 합니다.
* [!DNL GitHub] 조직 또는 엔터프라이즈 규칙, 응용 프로그램 승인, SSO(Single Sign-On), 토큰 권한 및 사용 제한이 액세스에 영향을 줄 수 있습니다.
* [!DNL Copilot] 사용 시 [!DNL GitHub] 계획 및 사용 규칙에 따라 요금이 발생할 수 있습니다.

>[!NOTE]
>
>연결 테스트가 성공하면 [!DNL GitHub] ID가 확인됩니다. [!DNL Copilot] 권한 또는 클라우드 작업을 만들 수 있는 권한이 있는지 확인하지 않습니다. 연결에 사용할 수 있는 모델 목록에서는 모든 실행 모드가 계정에 대해 인증되었음을 확인할 수 없습니다.

## [!DNL GitHub Copilot Agent]를 Workfront Fusion에 연결 {#connect-github-copilot-agent-to-workfront-fusion}

[!DNL GitHub] OAuth 연결 또는 [!DNL GitHub] 세분화된 토큰을 사용하여 [!DNL GitHub Copilot Agent]을(를) Workfront Fusion에 연결할 수 있습니다.

* [GitHub OAuth를 사용하여 GitHub Copilot 에이전트를 Workfront Fusion에 연결](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [세분화된 토큰을 사용하여 GitHub Copilot 에이전트를 Workfront Fusion에 연결](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### GitHub OAuth를 사용하여 GitHub Copilot 에이전트를 Workfront Fusion에 연결

1. 시나리오에 [!DNL GitHub Copilot Agent] 모듈을 추가합니다.
1. **[!UICONTROL 인증]** 필드에서 **[!UICONTROL GitHub OAuth]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL 연결]** 필드 옆에 있는 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.
1. 필요에 따라 다음 필드를 입력합니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 연결 이름]</td>
      <td>연결의 이름을 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 개인 저장소 액세스 허용]</td>
      <td>
       <p>선택 사항입니다. 이 옵션은 기본적으로 꺼져 있습니다. <b>Fusion에서 대기</b> 실행 모드만 사용하는 경우 이 기능을 끄십시오.</p>
       <p>[!DNL GitHub] OAuth 앱의 경우 이 옵션을 활성화하면 광범위한 <code>repo</code> 범위가 요청됩니다. 모듈에서 이름을 지정한 저장소에만 액세스 권한을 부여하지는 않습니다.</p>
       <p>이 옵션을 변경하는 경우 [!DNL GitHub]에 다시 연결하고 변경 내용을 승인하여 적용하십시오. 옵션을 해제해도 기존 부여가 취소되지 않습니다. 부여를 제거하려면 [!DNL GitHub]에서 응용 프로그램의 인증을 취소하십시오.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 ID]</td>
      <td>선택 사항 고급 필드. 사용자 지정 [!DNL GitHub] OAuth 클라이언트를 사용하려면 클라이언트 암호와 함께 해당 클라이언트 ID를 여기에 입력하십시오. Workfront Fusion OAuth 클라이언트를 사용하려면 이 필드와 클라이언트 암호를 비워 둡니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td>선택 사항 고급 필드. 클라이언트 ID를 입력한 경우 사용자 지정 [!DNL GitHub] OAuth 클라이언트에 대한 클라이언트 암호를 입력합니다. 프롬프트, 예제, 스크린샷 또는 지원 메시지에 클라이언트 암호를 포함하지 마십시오.</td>
     </tr>
    </tbody>
   </table>

1. **[!UICONTROL 계속]**&#x200B;을 클릭하고 [!DNL GitHub]에 로그인한 다음 응용 프로그램을 승인하십시오.
1. 생성한 연결을 선택합니다. 모듈이 나머지 필드를 로드합니다.

기본적으로 연결은 <code>읽기:user를 요청합니다</code> 개인 저장소에 대한 액세스 권한을 자체적으로 부여하지 않는 범위입니다. [!DNL GitHub] 앱 사용자 토큰을 사용하는 경우 [!DNL GitHub]에서 저장소 권한 및 설치 액세스를 구성하십시오. OAuth 범위를 선택하면 이러한 권한이 부여되지 않습니다.

[!DNL GitHub]에서 사용 가능한 새로 고침 토큰을 발급한 경우 Workfront Fusion에서 만료 중인 OAuth 자격 증명을 새로 고침합니다. 새로 고침 자격 증명이 누락, 만료 또는 취소된 경우 다시 연결해야 합니다.

### 세분화된 토큰을 사용하여 GitHub Copilot 에이전트를 Workfront Fusion에 연결

1. [!DNL GitHub]에서 수행하려는 작업에 적합하고 조직에서 허용하는 저장소 액세스 및 권한으로 세분화된 개인 액세스 토큰을 만듭니다.
1. 시나리오에 [!DNL GitHub Copilot Agent] 모듈을 추가합니다.
1. **[!UICONTROL 인증]** 필드에서 **[!UICONTROL GitHub 세분화된 토큰]**&#x200B;을 선택합니다.
1. **[!UICONTROL 연결]** 필드 옆에 있는 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.
1. 연결 이름을 입력하고 **[!UICONTROL GitHub 세분화된 토큰]** 필드에 토큰을 입력하십시오.
1. **[!UICONTROL 계속]**&#x200B;을 클릭한 다음 만든 연결을 선택합니다.

연결이 세분화된 토큰을 허용합니다(<code>github_pat_로 시작).</code>). <code>ghp_로 시작하는 클래식 개인 액세스 토큰을 거부합니다.</code>).

세분화된 토큰이 만료되면 교체해야 합니다. Workfront Fusion은 사용자가 제공한 토큰을 새로 고치지 않습니다.

연결에서 허용하는 세분화된 토큰에 모든 [!DNL Copilot] 작업을 수행할 수 있는 권한이 없을 수 있습니다. 권한 부여 오류를 표시하지 않기 위해 광범위한 권한을 부여하지 마십시오.

## [!DNL GitHub Copilot Agent] 모듈 및 해당 필드

[!DNL GitHub Copilot Agent] 모듈을 구성할 때 Workfront Fusion은 아래 나열된 필드를 표시합니다. 이와 함께 앱 또는 서비스의 액세스 수준과 같은 요인에 따라 추가적인 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [프롬프트 처리](#process-a-prompt)
* [실행 상태 가져오기](#get-execution-status)

### 프롬프트 처리

이 모듈은 [!DNL GitHub Copilot]에게 프롬프트를 보냅니다. 선택한 실행 모드에 따라 모듈은 텍스트 응답을 기다리거나 작업을 [!DNL GitHub]에 제출합니다.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>사용할 연결 유형을 선택하십시오. <b>[!UICONTROL GitHub OAuth]</b>(기본값) 또는 <b>[!UICONTROL GitHub 세분화된 토큰]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td>선택한 유형의 [!DNL GitHub] 연결을 선택하십시오. Workfront Fusion에 [!DNL GitHub Copilot Agent]을(를) 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Workfront Fusion에 GitHub Copilot 에이전트 연결</a>을 참조하십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 프롬프트]</td>
   <td>
    <p>보낼 텍스트를 입력하거나 매핑합니다. 프롬프트는 비워둘 수 없으며 32KiB의 UTF-8 데이터보다 클 수 없습니다. 제한은 문자가 아닌 바이트를 기준으로 합니다.</p>
    <p>프롬프트가 [!DNL GitHub] 및 [!DNL Copilot] (으)로 전송됩니다.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 모델]</td>
   <td>모델을 선택합니다. 모델 목록은 [!DNL GitHub] 계정에 따라 다릅니다. 기본값은 <b>[!UICONTROL Automatic]</b>입니다. <b>[!UICONTROL Automatic]</b>을(를) 선택하면 모듈이 사용된 모델을 보고하지 않습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 실행 모드]</td>
   <td>
    <p>모듈 실행 방법을 선택합니다.</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b>(기본값): 모듈이 텍스트 응답을 기다린 후 이후 모듈에서 사용할 수 있도록 합니다.</p>
      <p>자세한 내용은 <a href="#wait-in-fusion" class="MCXref xref">Fusion에서 대기</a>를 참조하십시오.</p></li>
     <li><p><b>[!UICONTROL GitHub에서 시작]</b>: 모듈이 [!DNL GitHub] 리포지토리에 대한 작업을 제출하고 [!DNL GitHub]에서 프롬프트를 인정한 후 반환됩니다. 모듈은 작업이 완료될 때까지 기다리지 않습니다.</p>
      <p>자세한 내용은 <a href="#start-on-github" class="MCXref xref">GitHub에서 시작</a>을 참조하세요.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>GitHub에서 <b>[!UICONTROL 시작]</b>을(를) 선택한 경우 <code>owner/repository</code> 형식으로 리포지토리를 입력하십시오. URL 또는 GitLab 저장소를 입력하지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 분기]</td>
   <td>GitHub에서 <b>[!UICONTROL 시작]</b>을(를) 선택한 경우 작업과 연결할 [!DNL GitHub] 분기의 이름을 입력하십시오. 이 필드를 비워 두면 기본 분기가 사용됩니다. 이 필드에서는 분기를 만들 수 없습니다.</td>
  </tr>
 </tbody>
</table>

#### Fusion에서 대기

모듈은 텍스트 응답을 기다린 후 시나리오의 이후 모듈에서 사용할 수 있도록 합니다.

* 응답은 텍스트만 표시됩니다. 모듈이 저장소 파일에 액세스하거나, 도구를 실행하거나, 분기를 만들거나, 커밋할 수 없습니다.
* 각 호출은 독립적입니다. 대기 세션을 다시 시작하거나 나중에 **[!UICONTROL 실행 상태 가져오기]** 모듈로 조회할 수 없습니다.
* 모듈이 이 모드에 대해 반환하는 실행 ID는 [!DNL GitHub] 클라우드 작업이 있음을 의미하지 않습니다.

이 모드를 사용하는 예는 [예: 시나리오에서 텍스트 응답 사용](#example-use-a-text-response-in-a-scenario)을 참조하십시오.

#### GitHub에서 시작

모듈은 사용자가 선택한 저장소에 대한 프롬프트를 제출하고 [!DNL GitHub]이(가) 제출을 승인하면 반환됩니다.

* 상태가 <code>인 결과가 제출되었습니다.</code> 작업이 완료되었음을 의미하지는 않습니다. 또한 분기, 커밋 또는 가져오기 요청이 생성되었음을 의미하지는 않습니다.
* [!DNL GitHub]의 원격 에이전트는 도구를 사용하고 [!DNL GitHub] 사용 권한 및 정책에 따라 저장소를 변경할 수 있습니다. **[!UICONTROL Fusion에서 대기]**&#x200B;의 텍스트 전용 제한은 이 모드에 적용되지 않습니다.
* [!DNL GitHub]은(는) 제출 후 작업의 런타임과 유지를 관리합니다. Workfront Fusion 시나리오를 중지해도 원격 작업이 취소되지 않습니다.
* 원격 작업을 취소할 모듈이 없습니다. Workfront Fusion은 시작 제출을 자동으로 다시 시도하지 않습니다.

>[!IMPORTANT]
>
>제출이 모호하게 실패하면 [!DNL GitHub] 작업이 이미 있을 수 있습니다. 다시 시도하기 전에 [!DNL GitHub] 작업 내역과 모듈이 반환한 실행 ID 또는 작업 URL을 확인하십시오. 이 모드에 대해 자동 다시 시도를 구성하지 마십시오. 먼저 확인하지 않고 시작 작업을 다시 제출하도록 시나리오 오류 처리를 구성하지 마십시오.

작업 대화 및 결과를 보려면 [!DNL GitHub]을(를) 사용합니다.

#### 출력

모듈이 **[!UICONTROL Data]** 컬렉션에 결과를 반환합니다. 반환되는 필드는 실행 모드에 따라 다릅니다.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>필드</b></td>
   <td><b>Fusion에서 대기</b></td>
   <td><b>GitHub에서 시작</b></td>
   <td><b>설명</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>예</td>
   <td>예</td>
   <td>Fusion에서 대기 의 경우 로컬 세션의 ID입니다. GitHub에서 시작의 경우 제출된 [!DNL GitHub] 작업의 ID입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 커넥터 상태]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>모듈의 결과. [!DNL GitHub] 작업의 최종 상태가 아닙니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 응답 텍스트(대기)]</td>
   <td>예</td>
   <td>아니요</td>
   <td>[!DNL Copilot]에서 생성한 텍스트입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 요청한 모델(대기)]</td>
   <td>예</td>
   <td>아니요</td>
   <td>요청한 모델의 ID입니다. <code>auto</code>일 수 있습니다. [!DNL GitHub]이(가) 사용한 모델일 필요는 없습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>아니요</td>
   <td>예</td>
   <td>입력한 저장소입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub 작업 URL (제공된 경우)]</td>
   <td>아니요</td>
   <td>때때로</td>
   <td>[!DNL GitHub]에서 제공하는 작업의 URL입니다. 실행 ID에서 작업 URL을 작성하지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 시작 위치]</td>
   <td>예</td>
   <td>아니요</td>
   <td>작업이 시작된 시간.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 완료 시간(대기)]</td>
   <td>예</td>
   <td>아니요</td>
   <td>응답이 완료된 시간.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 이 (시작)에 제출됨]</td>
   <td>아니요</td>
   <td>예</td>
   <td>작업이 제출되었을 때입니다. 지금은 작업이 완료된 시간이 아닙니다.</td>
  </tr>
 </tbody>
</table>

메타데이터를 포함하여 직렬화된 결과는 1MiB를 초과할 수 없습니다. 결과가 클수록 모듈에 오류가 발생합니다. 잘리지 않습니다.

### 실행 상태 가져오기

이 모듈은 [!DNL GitHub]에 시작한 작업의 상태를 읽습니다. 읽기 전용입니다. **[!UICONTROL Fusion에서 대기]** 세션이 아닌 **[!UICONTROL GitHub에서 시작]**&#x200B;을 통해 제출한 작업에 사용합니다.

모듈이 [!DNL GitHub]의 원격 세션 카탈로그를 읽습니다. 작업이 재개되거나, 프롬프트를 보내거나, 작업을 취소하거나, 클라우드 작업의 응답 텍스트를 반환하지 않습니다. 모듈에서 볼 수 있는 작업은 연결의 [!DNL GitHub] ID에 따라 다릅니다. 이 연결에 의해 만들어진 작업에만 국한되지 않습니다.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>사용할 연결 유형을 선택하십시오. <b>[!UICONTROL GitHub OAuth]</b> 또는 <b>[!UICONTROL GitHub 세분화된 토큰]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td>[!DNL GitHub] 연결을 선택하십시오. [!DNL GitHub] ID는 작업과 저장소를 볼 수 있어야 합니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>작업이 있는 저장소를 <code>owner/repository</code> 형식으로 입력하십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>작업을 시작할 때 <b>[!UICONTROL Process a prompt]</b> 모듈이 반환한 실행 ID를 입력하거나 매핑합니다.</td>
  </tr>
 </tbody>
</table>

모듈이 **[!UICONTROL Data]** 컬렉션에서 다음을 반환합니다.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Execution ID]</td>
   <td>요청한 실행 ID.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub repository]</td>
   <td>선택한 저장소입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Provider state available]</td>
   <td><code>true</code> [!DNL GitHub]에서 작업 상태를 제공한 경우. 그렇지 않으면 <code>false</code>입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub 작업 상태]</td>
   <td>[!DNL GitHub]이(가) 보고한 것과 정확히 같은 작업 상태입니다. 사용 가능한 상태가 없으면 이 필드가 반환되지 않습니다. 누락 또는 유휴 상태라고 해서 작업이 완료된 것은 아닙니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 시작 위치]</td>
   <td>[!DNL GitHub]이(가) 작업이 시작되었다고 보고하는 시간입니다.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 업데이트 날짜]</td>
   <td>[!DNL GitHub]이(가) 작업을 마지막으로 수정한 것으로 보고하는 시간입니다.</td>
  </tr>
 </tbody>
</table>

작업이 표시되지 않으면 모듈이 <code>NOT_FOUND를 반환합니다.</code> 오류. 작업이 아직 인덱싱되지 않았거나 연결에 액세스할 수 없거나 더 이상 유지되지 않을 수 있습니다. 그 실수는 그 과제가 결코 존재하지 않았음을 증명하지 못한다. 대화 및 결과를 보려면 **[!UICONTROL 프롬프트를 처리]**&#x200B;하는 작업 URL 또는 [!DNL GitHub] 작업 기록을 사용하십시오.

## 예: 시나리오에서 텍스트 응답 사용

1. 시나리오에 **[!UICONTROL GitHub Copilot 에이전트]** > **[!UICONTROL 프롬프트 처리]** 모듈을 추가합니다.
1. 인증 유형 및 연결을 선택합니다.
1. **[!UICONTROL 모델]**&#x200B;을(를) **[!UICONTROL 자동]**(으)로 설정한 상태로 두고 **[!UICONTROL 실행 모드]** 필드에서 **[!UICONTROL Fusion에서 대기]**&#x200B;를 선택합니다.
1. **[!UICONTROL 프롬프트]** 필드에 중요한 정보가 포함되지 않은 프롬프트를 입력하십시오. 예: `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. 모듈을 실행합니다.
1. 다음 모듈에서 **[!UICONTROL 데이터]** > **[!UICONTROL 응답 텍스트(대기)]**&#x200B;를 매핑합니다.

응답 문구는 다양합니다. 저장소를 검사하거나 커밋을 만들어야 하는 요청에는 **[!UICONTROL Fusion에서 대기]**&#x200B;를 사용하지 마십시오.

## 시간 초과

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

모듈에 대한 시간 제한은 15분입니다. 시간 제한에는 연결 유효성 검사 및 시작이 포함됩니다. [!DNL GitHub] 작업이 실행되는 시간은 제한되지 않습니다.

시간 제한을 늘려도 권한 오류가 수정되지 않으며, 저장소 도구에 대한 **[!UICONTROL Fusion에서 대기]** 액세스 권한을 제공하지 않습니다.

## 문제 해결

이러한 모듈의 오류 이름은 <code>CopilotAgentError입니다.</code>. 일부 오류에는 세션 생성 또는 프롬프트 제출과 같이 오류가 발생한 단계가 포함됩니다. 스테이지를 사용하여 시간 초과에서 액세스 실패를 알립니다.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">연결이 만료되었거나 인증 오류가 발생했습니다.</td>
   <td>[!DNL GitHub] OAuth 연결을 다시 연결하거나 만료된 세분화된 토큰을 바꾸십시오. 새로 고침으로 인해 해지된 액세스가 복원될 수 없습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">사용할 수 없음, 정책 또는 권한 부여 오류가 발생합니다.</td>
   <td>계정의 [!DNL Copilot] 자격, 응용 프로그램 승인, 토큰 및 저장소 권한 및 [!DNL GitHub] 정책을 검토하십시오. 403 오류만으로는 원인을 식별할 수 없습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">시간 초과 발생</td>
   <td>관리자에게 모듈 시간 제한을 확인하도록 요청하십시오. 시간 제한에는 시작 및 유효성 검사가 포함됩니다. GitHub 제출 시 시작 시간이 초과되면 다시 제출하기 전에 [!DNL GitHub] 작업 기록을 확인하십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">모델 목록이 로드되지 않음</td>
   <td>연결 및 서비스에 대한 액세스 권한을 확인합니다.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> 가져오기 실행 상태에서</td>
   <td>저장소, 실행 ID 및 [!DNL GitHub] 가시성을 확인합니다. 작업이 아직 인덱싱되지 않았거나 더 이상 유지되지 않을 수 있습니다.</td>
  </tr>
  <tr>
   <td role="rowheader">속도 제한 오류 발생</td>
   <td>[!DNL GitHub] 사용 및 할당량을 확인하세요. GitHub에서 모호한 시작 작업을 자동으로 다시 제출하지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">TLS 또는 네트워크 오류 발생</td>
   <td>관리자에게 인증서, DNS, 연결 및 프록시 요구 사항을 확인하십시오. TLS 확인을 비활성화하지 마십시오.</td>
  </tr>
  <tr>
   <td role="rowheader">프롬프트 또는 결과가 너무 큼</td>
   <td>프롬프트의 콘텐츠나 요청하는 응답의 크기를 줄입니다. 제한은 문자가 아닌 바이트를 기반으로 합니다.</td>
  </tr>
 </tbody>
</table>

## 데이터 처리

* 프롬프트가 [!DNL GitHub] 및 [!DNL Copilot]&#x200B;(으)로 전송되고 결과가 시나리오의 이후 모듈로 유입될 수 있습니다.
* 원격 작업은 [!DNL GitHub]의 정책에 따라 저장소 컨텍스트 및 작업 기록을 유지할 수 있습니다. 로컬 세션을 삭제해도 원격 기록은 삭제되지 않습니다.
* Workfront Fusion 연결에 자격 증명을 저장합니다. 프롬프트, 소스 코드, 출력 예제 또는 스크린샷에 절대 넣지 마십시오.
