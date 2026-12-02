---
title: Power BI 모듈
description: Adobe Workfront Fusion에는 Adobe Workfront 라이선스 외에도 Adobe Workfront Fusion 라이선스가 필요합니다.
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 16%
---
# [!DNL Power BI]개 모듈

[!DNL Power BI]은(는) 관련자들에게 데이터를 시각화하고 제공할 수 있는 애플리케이션입니다. 다양한 소스에서 데이터를 가져올 수 있습니다.

>[!NOTE]
>
>Workfront Fusion은 데이터 소스가 아닙니다. Workfront Fusion은 데이터 소스를 만들고 사용할 수 있지만 데이터를 저장하지 않습니다.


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
   <p>조직에 Workfront 자동화 및 통합이 포함되지 않은 Select 또는 Prime Workfront 패키지가 있는 경우 Adobe Workfront Fusion을 구매해야 합니다.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

이 테이블의 정보에 대한 자세한 내용은 [설명서의 액세스 요구 사항](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)을 참조하십시오.

Adobe Workfront Fusion 라이선스에 대한 자세한 내용은 [Adobe Workfront Fusion 라이선스](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)를 참조하십시오.

+++

## Microsoft Power BI API 정보

Microsoft Power BI 커넥터는 다음을 사용합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">기본 URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 버전</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 태그</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## [!DNL Power BI]를 Workfront Fusion에 연결 {#connect-power-bi-to-workfront-fusion}

* [개인 계정을 사용하여 Power BI을 Workfront Fusion에 연결](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [서비스 주체를 사용하여 Power BI을 Workfront Fusion에 연결](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### 개인 계정을 사용하여 Power BI을 Workfront Fusion에 연결

개인 계정으로 [!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 [Adobe Workfront Fusion 연결 만들기 - 기본 지침](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md)을 참조하십시오.

### 서비스 주체를 사용하여 Power BI을 Workfront Fusion에 연결

개인 계정 대신 서비스 주체(애플리케이션 API 연결)를 사용하는 연결을 만들 수 있습니다. 이 기능은 연결을 특정 사용자가 아닌 응용 프로그램 또는 서비스 ID로 실행하려는 경우에 유용합니다. 이 기능은 예를 들어 해당 사용자가 회사를 퇴사하거나 암호를 변경하는 경우 통합이 중단되지 않도록 유용할 수 있습니다.

+++ 를 확장하여 서비스 주체를 사용하여 Power BI을 Adobe Workfront Fusion에 연결하는 방법에 대한 지침을 봅니다.

>[!IMPORTANT]
>
>이 연결 유형은 [앱](#apps) 범주의 모듈을 제외한 모든 [!DNL Power BI] 모듈에서 사용할 수 있습니다. 앱 모듈은 서비스 주체 인증을 지원하지 않습니다. 이를 사용하려면 개인 계정에 대한 연결을 만드십시오.

* [서비스 주체를 사용하여 Power BI을 Workfront Fusion에 연결하기 위한 사전 요구 사항](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Microsoft Entra ID에서 앱 등록 만들기](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [클라이언트 암호 만들기](#create-a-client-secret-service-principal)
* [연결 세부 정보 수집](#collect-your-connection-details-service-principal)
* [서비스 주체에게 Power BI에 대한 액세스 권한 부여](#give-the-service-principal-access-to-power-bi)
* [연결 만들기](#create-the-connection-service-principal)

#### 서비스 주체를 사용하여 Power BI을 Workfront Fusion에 연결하기 위한 사전 요구 사항

이 연결을 만들려면 다음이 필요합니다.

* **전역 관리자** 또는 **응용 프로그램 관리자**&#x200B;가 앱을 등록하기 위해 Microsoft Entra ID에 액세스합니다. 이 액세스 권한이 없는 경우 IT 또는 ID 팀의 사용자에게 해당 단계를 완료하도록 요청하십시오.
* 서비스 주체에게 Power BI 콘텐츠에 대한 액세스 권한을 제공하기 위해 Power BI에 대한 관리자 액세스 권한. 이 사용자는 Microsoft Entra ID를 관리하는 사용자와 다른 경우가 많습니다.

#### Microsoft Entra ID(서비스 주체)에서 앱 등록을 만듭니다. {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. [!DNL Microsoft Entra] 관리 센터에 로그인합니다.
1. **[!UICONTROL 앱 등록]** > **[!UICONTROL 새 등록]**(으)로 이동합니다.
1. 앱에 인식할 수 있는 명확한 이름을 지정합니다. 예: `Workfront Fusion Power BI Integration`.
1. **[!UICONTROL 리디렉션 URI]**&#x200B;을 비워 둡니다. 이 연결에는 브라우저를 통해 로그인하는 사용자가 포함되지 않습니다.
1. **[!UICONTROL 등록]**&#x200B;을 선택하세요.
1. [클라이언트 암호를 만드세요](#create-a-client-secret-service-principal).

#### 클라이언트 암호 만들기 {#create-a-client-secret-service-principal}

1. 새 앱 등록에서 **[!UICONTROL 인증서 및 암호]**(으)로 이동합니다.
1. **[!UICONTROL 새 클라이언트 암호]**&#x200B;를 선택하고 설명을 추가한 다음 만료 기간을 선택하십시오.
1. **[!UICONTROL 추가]**&#x200B;를 선택합니다.
1. 암호의 **[!UICONTROL 값]**&#x200B;을(를) 즉시 복사합니다. 한 번만 표시됩니다. 복사하기 전에 다른 곳으로 이동하면 새 파일을 만들어야 합니다.
1. [연결 세부 정보 수집](#collect-your-connection-details-service-principal)을 계속합니다.

#### 연결 세부 정보 수집(서비스 주체) {#collect-your-connection-details-service-principal}

1. 앱 등록의 **[!UICONTROL 개요]** 페이지에서 다음 값을 참고하십시오. 모듈에서 연결을 만들 때 이를 입력합니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 테넌트 ID]</td>
      <td>개요 페이지에서 <b>디렉터리(테넌트) ID</b> 레이블이 지정되었습니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 ID]</td>
      <td>개요 페이지에서 <b>응용 프로그램(클라이언트) ID</b> 레이블이 지정되었습니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td><a href="#create-a-client-secret-service-principal" class="MCXref xref">클라이언트 암호 만들기</a>에서 복사한 값입니다.</td>
     </tr>
    </tbody>
   </table>

1. [Power BI에 대한 서비스 사용자 액세스 권한을 부여](#give-the-service-principal-access-to-power-bi)합니다.

#### 서비스 주체에게 Power BI에 대한 액세스 권한 부여

Microsoft Entra ID에서 앱을 등록하면 해당 ID만 생성됩니다. 아직 앱에 [!DNL Power BI] 데이터에 대한 액세스 권한을 부여하지 않습니다. [!DNL Power BI]에서 해당 액세스 권한을 부여합니다.

자세한 내용은 Power BI 설명서를 참조하십시오.

#### 연결 만들기 {#create-the-connection-service-principal}

1. [!DNL Power BI] 모듈에서 [!UICONTROL 연결] 필드 옆의 **[!UICONTROL 추가]**&#x200B;를 클릭하여 **[!UICONTROL 연결 만들기]** 상자를 엽니다.
1. [!UICONTROL 연결 유형] 필드에서 **[!UICONTROL Microsoft Power BI(응용 프로그램 API)]**&#x200B;을(를) 선택합니다.
1. 다음 필드를 채웁니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 연결 이름]</td>
      <td>생성 중인 연결의 이름을 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 테넌트 ID]</td>
      <td>앱 등록의 개요 페이지에서 <b>디렉터리(테넌트) ID</b>를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 ID]</td>
      <td>앱 등록의 개요 페이지에서 <b>응용 프로그램(클라이언트) ID</b>을(를) 입력하십시오.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td><a href="#create-a-client-secret-service-principal" class="MCXref xref">클라이언트 암호 만들기</a>에서 복사한 클라이언트 암호 값을 입력하십시오.</td>
     </tr>
    </tbody>
   </table>

1. 연결을 저장하고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭합니다.

   모든 것이 올바르게 설정되면 연결이 성공적으로 검증됩니다.

+++

## [!DNL Power BI] 모듈 및 해당 필드

[!DNL Power BI]를 구성할 때 Workfront Fusion은 아래 나열된 필드를 표시합니다. 이와 함께 앱 또는 서비스의 액세스 수준과 같은 요인에 따라 추가적인 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [Adobe Workfront Fusion에서 한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [대시보드](#dashboards)
* [보고서](#reports)
* [데이터 세트](#dataset)
* [앱](#apps)
* [기타](#other)

### 대시보드

* [대시보드 만들기](#create-a-dashboard)
* [대시보드 가져오기](#get-a-dashboard)
* [대시보드 타일 가져오기](#get-a-dashboard-tile)
* [목록 대시보드 타일](#list-dashboard-tiles)
* [목록 대시보드](#list-dashboards)

#### [!UICONTROL 대시보드 만들기]

이 작업 모듈은 새 대시보드를 만듭니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 이름]</td>
      <td>대시보드의 이름을 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>새 대시보드를 소유할 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 대시보드 가져오기]

이 작업 모듈은 지정된 대시보드의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 대시보드 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 메타데이터를 검색할 대시보드를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 대시보드 ID]</td>
      <td>
        <p>메타데이터를 검색할 대시보드의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>메타데이터를 검색할 대시보드를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 대시보드 타일 가져오기]

이 작업 모듈은 지정된 대시보드 타일의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 대시보드 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 검색할 대시보드 세부 정보를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 대시보드 ID]</td>
      <td>
        <p>세부 정보를 검색할 대시보드의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 타일 ID]</td>
      <td>세부 정보를 검색할 [!DNL Power BI] 타일의 ID를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>검색할 타일을 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 대시보드 타일 나열]

이 검색 모듈은 대시보드 타일 목록을 검색합니다.

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 대시보드 ID 입력]</td>
    <td>
      <p>옵션을 선택하거나 매핑하여 타일을 나열할 대시보드를 선택합니다.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 대시보드 ID]</td>
    <td>
      <p>나열할 타일이 포함된 대시보드의 ID를 입력하거나 매핑합니다.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
    <td>나열할 타일이 포함된 대시보드를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 제한]  </td>
    <td>
      <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL 대시보드 나열]

이 검색 모듈은 대시보드 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>
        <p>나열할 대시보드를 소유한 그룹의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

### 보고서

* [보고서 복사](#copy-a-report)
* [보고서 삭제](#delete-a-report)
* [보고서 가져오기](#get-a-report)
* [목록 보고서](#list-reports)

#### [!UICONTROL 보고서 복사]

이 작업 모듈은 기존 보고서를 복사합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 복사할 보고서를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>복사할 보고서의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>복사할 보고서를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 새로 복사된 보고서 이름]</td>
      <td>새 보고서의 이름을 입력하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 보고서 삭제]

이 작업 모듈은 보고서를 삭제합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 삭제할 보고서를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>삭제할 보고서의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>삭제할 보고서를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 보고서 가져오기]

이 작업 모듈은 지정된 보고서의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 메타데이터를 검색할 보고서를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>메타데이터를 검색할 보고서의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>메타데이터를 검색할 보고서를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 보고서 나열]

이 검색 모듈은 보고서 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>
        <p>나열할 보고서를 소유하는 그룹의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>


### 데이터 세트

* [데이터 세트 테이블에서 행 추가/삭제](#add-or-delete-rows-in-a-dataset-table)
* [데이터 세트 만들기](#create-a-dataset)
* [데이터 세트 삭제](#delete-a-dataset)
* [데이터 세트 가져오기](#get-a-dataset)
* [데이터 세트 나열](#list-datasets)
* [데이터 세트 새로 고침](#refresh-a-dataset)

#### [!UICONTROL 데이터 집합 테이블에서 행 추가 또는 삭제]

이 작업 모듈은 지정된 푸시 데이터 세트 테이블의 행을 추가하거나 삭제합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 테이블 입력]</td>
      <td>옵션을 선택하거나 매핑하여 조정할 테이블이 포함된 데이터 세트를 선택합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터 세트 ID]</td>
      <td>추가하거나 삭제할 행이 포함된 데이터 세트의 ID를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 테이블 이름]  </td>
      <td>
        <p>추가하거나 삭제할 행이 포함된 테이블의 이름을 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>데이터 세트를 소유하는 그룹의 ID를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 작업 선택]</td>
      <td>
        <p>수행할 작업을 선택하거나 매핑합니다.</p>
        <ul>
          <li>
            <p>[!UICONTROL 행 추가]</p>
          </li>
          <li>
            <p>[!UICONTROL 모든 행 삭제]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 행]</td>
      <td>
        <p>행 필드를 추가합니다.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 키]</b>
            </p>
            <p>키 이름을 입력하거나 매핑합니다.</p>
          </li>
          <li>
            <p><b>[!UICONTROL 필드 형식]</b>
            </p>
            <p>필드 유형을 선택하거나 매핑합니다.</p>
            <ul>
              <li>
                <p>부울</p>
              </li>
              <li>
                <p>일자</p>
              </li>
              <li>
                <p>텍스트</p>
              </li>
              <li>
                <p>숫자</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL 값]</p>
            <p>키 값을 입력하거나 매핑합니다.</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 데이터 집합 만들기]

이 작업 모듈은 새 데이터 세트를 만듭니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 이름]</td>
      <td>데이터 세트의 이름을 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>새 데이터 세트를 소유할 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 기본 모드]</td>
      <td>
        <p>데이터 세트에 대한 기본 모드 선택 또는 매핑:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>: 다음에 대한 실시간 연결이 있는 데이터 집합입니다. [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As On Prem]</b>: [!DNL On-premise Analysis] 서비스에 대한 실시간 연결이 있는 데이터 집합입니다.</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>: 로 데이터를 푸시하기 위해 프로그래밍 방식으로 액세스할 수 있는 데이터 세트 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>: 데이터 스트리밍을 지원하고 데이터를 로 푸시하기 위해 프로그래밍 방식으로 액세스할 수 있는 데이터 세트입니다 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>: 데이터 스트리밍을 지원하는 데이터 세트</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 테이블]</td>
      <td>데이터 세트에 테이블을 추가합니다. 필드의 경우 <a href="#Table" class="MCXref_0">테이블 필드</a>를 참조하십시오.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>데이터 소스를 추가합니다. 필드의 경우 <a href="#Data" class="MCXref_0">데이터 원본 필드</a>를 참조하세요.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>데이터 세트에 대한 의도적인 정책을 선택하거나 매핑합니다.</p>
        <ul>
          <li>
            <p>[!UICONTROL 없음]</p>
          </li>
          <li>
            <p>[!UICONTROL 기본 FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### 테이블 필드

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 이름]</td>
      <td>
        <p>  테이블 이름을 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 열]</td>
      <td>
        <p>열을 추가합니다.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 이름]</b>
            </p>
            <p>열 이름을 입력(매핑)합니다.</p>
          </li>
          <li>
            <p><b>[!UICONTROL 데이터 형식]</b>
            </p>
            <p>데이터 유형 선택 또는 매핑:</p>
            <ul>
              <li>
                <p>[!UICONTROL String]</p>
              </li>
              <li>
                <p>[!UICONTROL 정수]</p>
              </li>
              <li>
                <p>[!UICONTROL 부울]</p>
              </li>
              <li>
                <p>[!UICONTROL Date Time]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL 형식 문자열]</b>
            </p>
            <p>형식 문자열을 입력(매핑)합니다.</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 행]</td>
      <td>행 세부 정보를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 측정값]</td>
      <td>테이블에 대한 측정값을 추가합니다.</td>
    </tr>
  </tbody>
</table>

##### 데이터 소스 필드

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터베이스]  </td>
      <td>
        <p>사용할 데이터베이스를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>사용할 서버의 이름을 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>사용할 URL을 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터 소스 ID]</td>
      <td>
        <p>  데이터 소스의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터 소스 유형]  </td>
      <td>
        <p>데이터 소스 유형을 선택하거나 매핑합니다. 예: SQL.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 게이트웨이 ID]  </td>
      <td>사용할 게이트웨이의 ID를 입력하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 데이터 집합 삭제]

이 작업 모듈은 데이터 세트를 삭제합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 삭제할 데이터 세트를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>삭제할 데이터 세트의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>삭제하려는 데이터 세트를 소유하는 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 데이터 세트 가져오기]

이 작업 모듈은 지정된 데이터 세트의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID 입력]</td>
      <td>
        <p>옵션을 선택하거나 매핑하여 메타데이터를 검색할 보고서를 선택합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>메타데이터를 검색할 데이터 세트의 ID를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>메타데이터를 검색할 데이터 세트를 소유하는 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 데이터 세트 나열]

이 검색 모듈은 데이터 세트 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>메타데이터를 검색할 보고서를 소유한 그룹의 ID를 선택하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]</td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 데이터 집합 새로 고침]

이 작업 모듈은 지정된 데이터 세트를 새로 고칩니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터 세트 입력]</td>
      <td>옵션을 선택하거나 매핑하여 새로 고칠 데이터 세트를 선택합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 데이터 세트 ID]</td>
      <td>새로 고침할 데이터 세트의 ID를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 테이블 이름]  </td>
      <td>
        <p>추가하거나 삭제할 행이 포함된 테이블의 이름을 입력하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 그룹 ID]  </td>
      <td>데이터 세트를 소유하는 그룹의 ID를 입력하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 알림 옵션]  </td>
      <td>
        <p>알림 옵션을 선택하거나 매핑합니다.</p>
        <ul>
          <li>
            <p>완료 시 [!UICONTROL Mail]</p>
          </li>
          <li>
            <p>[!UICONTROL 실패 시 메일]</p>
          </li>
          <li>
            <p>[!UICONTROL 알림 없음]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### 앱

>[!NOTE]
>
>앱 모듈은 서비스 사용자 연결 유형을 지원하지 않습니다. 자세한 내용은 [서비스 주체를 사용하여 Power BI을 Workfront Fusion에 연결](#connect-power-bi-to-workfront-fusion-using-a-service-principal)을 참조하십시오.

* [앱 가져오기](#get-an-app)
* [앱의 대시보드 가져오기](#get-an-apps-dashboard)
* [앱의 보고서 가져오기](#get-an-apps-report)
* [앱 대시보드 나열](#list-apps-dashboards)
* [앱 보고서 나열](#list-apps-reports)
* [목록 앱](#list-apps)
* [앱 시청](#watch-apps)

#### [!UICONTROL 앱 가져오기]

이 작업 모듈은 지정된 앱의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 앱 ID]  </td>
      <td>
        <p>검색할 앱의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱의 대시보드 가져오기]

이 작업 모듈은 지정된 앱 대시보드의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 앱 ID]  </td>
      <td>
        <p>검색할 대시보드가 포함된 앱의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>  검색할 대시보드의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱의 보고서 가져오기]

이 작업 모듈은 지정된 앱 보고서의 메타데이터를 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 앱 ID]  </td>
      <td>
        <p>검색할 보고서가 포함된 앱의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 보고서 ID]</td>
      <td>
        <p>  검색할 보고서의 ID를 선택하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱 나열]

이 검색 모듈은 설치된 모든 앱 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱 대시보드 나열]

이 검색 모듈은 지정된 앱에서 대시보드 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 앱 ID]</td>
      <td>대시보드를 나열할 앱의 ID를 선택하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱 보고서 나열]

이 검색 모듈은 지정된 앱에서 모든 보고서 목록을 검색합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 앱 ID]</td>
      <td>보고서를 나열할 앱의 ID를 선택하거나 매핑합니다.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 앱 시청]

이 트리거 모듈은 앱이 업데이트될 때 시나리오를 시작합니다.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 제한]  </td>
      <td>
        <p>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</p>
      </td>
    </tr>
  </tbody>
</table>

### 기타

#### [!UICONTROL API 호출 만들기]

이 작업 모듈은 [!DNL Power BI] API에 대한 API 호출을 수행합니다.

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Power BI] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion 연결 만들기 - 기본 지침</a>을 참조하십시오.</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 경로]</p>
      </td>
      <td>
        <p><code>https://api.powerbi.com</code>와 관련된 경로를 입력합니다. 예: <code>/v1.0/myorg/datasets</code>.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 메서드]</p>
      </td>
      <td>
        <p>API 호출을 구성하는 데 필요한 [!UICONTROL HTTP] 요청 메서드를 선택합니다. 자세한 내용은 [!UICONTROL HTTP] 요청 메서드를 참조하십시오.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 헤더]</td>
      <td>
        <p>표준 JSON 오브젝트 형태로 요청의 헤더를 추가합니다.</p>
        <p>예: <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion은 인증 헤더와 x-api-key 헤더를 자동으로 추가합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 쿼리 문자열]  </td>
      <td>
        <p>요청 쿼리 문자열을 입력합니다.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 본문]</td>
   <td> <p>표준 JSON 오브젝트 형식으로 API 호출에 대한 본문 콘텐츠를 추가합니다.</p> <p>메모:  <p>JSON에서 <code>if</code>와 같은 조건문을 사용할 때는 따옴표를 조건문 외부에 배치해야 합니다.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
