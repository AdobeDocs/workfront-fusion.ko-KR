---
title: Acrobat 모듈의 Analyzer
description: Adobe Workfront Fusion 시나리오에서 문서를 Acrobat의 Analyzer에 업로드하고, 처리된 문서를 검색하고, 여기에서 추출된 구조화된 인사이트를 검색할 수 있습니다.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# [!DNL Analyzer in Acrobat] 모듈

Adobe Workfront Fusion 시나리오에서 문서를 [!DNL Analyzer in Acrobat]에 업로드하고, 처리된 문서를 검색하고, 문서에서 추출된 구조화된 인사이트를 검색할 수 있습니다.

[!DNL Analyzer in Acrobat]은(는) 문서(PDF, DOC 및 DOCX)를 처리하고 구조화되고 감사 가능한 통찰력을 추출합니다. 추출된 값을 사용하여 워크플로우를 자동화할 수 있습니다. 예를 들어, 요청에 첨부된 계약에서 양식을 채울 수 있습니다.

시나리오 만드는 방법에 대한 지침은 [시나리오 만들기: 문서 색인](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)의 문서를 참조하십시오.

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

[!DNL Analyzer in Acrobat] 모듈을 사용하려면 Adobe Developer Console에 기술 계정이 있어야 합니다. 기술 계정은 OAuth 서버 간 인증을 사용하므로 개별 사용자의 로그인에 따라 연결이 달라지지 않습니다.

기술 계정을 만들려면 개발자 액세스 권한이 있거나 조직의 시스템 관리자여야 합니다.

기술 계정 만들기에 대한 지침은 Adobe Acrobat 개발자 설명서에서 [Adobe Acrobat Sign Analyzer REST API 개요](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)를 참조하십시오.

문서를 업로드하려면 연결이 사용자를 대신하여 작동해야 합니다. 해당 사용자는 기술 계정과 동일한 계정에 있어야 하며 허용 목록에추가된여야 합니다. 사용자 허용 목록에 추가에 대한 자세한 내용은 [Adobe Acrobat Analyzer REST API 개요](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)에서 &quot;액세스 대신 X 사용&quot;을 참조하십시오.

## [!DNL Analyzer in Acrobat]를 Workfront Fusion에 연결 {#connect-analyzer-in-acrobat-to-workfront-fusion}

[!DNL Analyzer in Acrobat]에 대한 연결을 만들려면 Adobe Developer Console 프로젝트에 있는 OAuth 서버 간 자격 증명의 클라이언트 ID, 클라이언트 암호 및 범위가 필요합니다. 자세한 내용은 [필수 구성 요소](#prerequisites)를 참조하십시오.

1. [!DNL Analyzer in Acrobat] 모듈에서 **[!UICONTROL 연결]** 필드 옆에 있는 **[!UICONTROL 추가]**&#x200B;를 클릭합니다.
1. 다음 필드를 채웁니다.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 연결 이름]</td>
      <td>연결의 이름을 입력합니다.</td>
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
      <td role="rowheader">[!UICONTROL Adobe IMS 환경] (고급)</td>
      <td>자격 증명에 대한 액세스 토큰을 발급하는 Adobe IMS 환경을 선택합니다. 기본값은 <b>[!UICONTROL Production]</b>입니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL On-behalf user]</td>
      <td>
       <p>이 연결이 대신하여 수행하는 사용자를 <code>email:{email}</code> 또는 <code>userid:{userGuid}</code> 형식으로 입력하십시오.</p>
       <p>문서를 업로드하려면 이 필드가 필요합니다. 다른 작업에는 선택 사항입니다. 사용자는 기술 계정과 동일한 계정에 있어야 하며 허용 목록에추가된여야 합니다. 이 필드를 비워 두면 호출자는 액세스 토큰에서 가져옵니다.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 ID]</td>
      <td>Adobe Developer Console 자격 증명에서 클라이언트 ID를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 클라이언트 암호]</td>
      <td>Adobe Developer Console 자격 증명에서 클라이언트 암호를 입력합니다.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 범위]</td>
      <td>Adobe Developer Console 자격 증명에서 쉼표로 구분된 범위를 입력합니다. 기본값은 <code>openid,AdobeID,additional_info.projectedProductContext</code>입니다.</td>
     </tr>
    </tbody>
   </table>

1. 연결을 만들고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭하세요.

## [!DNL Analyzer in Acrobat] 모듈 및 해당 필드

[!DNL Analyzer in Acrobat] 모듈을 구성할 때 Workfront Fusion은 아래 나열된 필드를 표시합니다. 이와 함께 앱 또는 서비스의 액세스 레벨과 같은 요인에 따라 추가적인 [!DNL Analyzer in Acrobat] 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [문서](#documents)
* [속성](#attributes)
* [기타](#other)

### 문서

* [문서 찾기](#find-documents)
* [추출된 값 가져오기](#get-extracted-values)
* [문서 업로드](#upload-a-document)

#### [!UICONTROL 문서 찾기]

이 모듈은 문서를 검색하거나 처리 상태를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Analyzer in Acrobat] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Acrobat의 Analyzer를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 필터 표현식]</td>
   <td>필터 식을 [!DNL Analyzer in Acrobat] <code>FilterExpression</code> 개체로 입력하거나 매핑합니다. 개체가 중첩 <code>andExpressions</code> 또는 <code>filter</code>을(를) 지원합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 제한]</td>
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 문서 수를 입력하거나 매핑합니다. 기본값은 <code>10</code>입니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 문서 ID]</td>
   <td>찾으려는 각 문서에 대해 <b>항목 추가</b>를 클릭하고 문서의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 컬렉션 ID]</td>
   <td>찾으려는 문서가 포함된 컬렉션의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 커넥터 ID]</td>
   <td>문서를 가져온 커넥터의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 속성 ID]</td>
   <td>문서를 필터링할 각 특성에 대해 <b>항목 추가</b>를 클릭하고 특성의 ID를 입력하거나 매핑하십시오.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 상태]</td>
   <td>문서를 필터링할 각 처리 상태에 대해 <b>항목 추가</b>를 클릭하고 상태를 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 추출된 값 가져오기]

이 모듈은 문서 세부 정보와 추출된 속성 값을 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Analyzer in Acrobat] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Acrobat의 Analyzer를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 문서 ID]</td>
   <td>세부 정보 및 추출된 값을 검색할 문서의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 컬렉션 ID]</td>
   <td>문서가 포함된 컬렉션의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 문서 업로드]

이 모듈은 처리를 위해 문서를 [!DNL Analyzer in Acrobat]에 업로드합니다.

>[!NOTE]
>
>문서를 업로드하려면 연결에 **[!UICONTROL 대신 사용자]** 필드가 필요합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Analyzer in Acrobat] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Acrobat의 Analyzer를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 소스 파일]</td>
   <td>이전 모듈에서 소스 파일을 선택하거나 소스 파일의 이름과 데이터를 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 컬렉션 ID]</td>
   <td>문서를 추가할 각 컬렉션에 대해 <b>항목 추가</b>를 클릭하고 컬렉션의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 속성

* [관련 속성 찾기](#find-relevant-attributes)

#### [!UICONTROL 관련 특성 찾기]

이 모듈은 검색에 사용할 수 있는 속성 그룹을 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Analyzer in Acrobat] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Acrobat의 Analyzer를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 포함]</td>
   <td>응답에 포함할 각 특성 소스에 대해 <b>항목 추가</b>를 클릭하고 소스를 입력하거나 매핑합니다. 추가하지 않으면 모듈의 기본값은 <code>user</code>입니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>응답에 포함할 각 추가 필드에 대해 <b>항목 추가</b>를 클릭하고 필드를 입력하거나 매핑하십시오. 추가하지 않으면 응답이 확장되지 않습니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Exclude]</td>
   <td>응답에서 제외하려는 각 특성 상태에 대해 <b>항목 추가</b>를 클릭하고 상태를 입력하거나 매핑하십시오. 추가하지 않으면 속성이 제외되지 않습니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 컬렉션 ID]</td>
   <td>속성을 필터링할 컬렉션의 ID(UUID)를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 기타

* [사용자 정의 API 호출하기](#make-a-custom-api-call)

#### [!UICONTROL 사용자 정의 API 호출하기]

이 모듈은 조직의 [!DNL Analyzer in Acrobat] API에 대한 사용자 지정 API 호출을 만듭니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 연결]</td>
   <td> <p>[!DNL Analyzer in Acrobat] 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Acrobat의 Analyzer를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>[!DNL Analyzer in Acrobat] 기본 URL에 상대적인 경로를 입력하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL 메서드]</p> </td> 
   <td> <p>API 호출을 구성하는 데 필요한 HTTP 요청 메서드를 선택합니다. 자세한 내용은 <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP 요청 메서드</a>를 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 헤더]</td> 
   <td> <p>표준 JSON 오브젝트 형태로 요청의 헤더를 추가합니다.</p> <p>예: <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion은 자동으로 인증 헤더를 추가합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 쿼리 문자열]</td> 
   <td> <p>요청 쿼리 문자열을 입력합니다. 각 키/값 쌍에 대해 <b>항목 추가</b>를 클릭하고 키와 값을 입력하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 본문]</td> 
   <td> <p>표준 JSON 오브젝트 형식으로 API 호출에 대한 본문 콘텐츠를 추가합니다.</p> <p>메모:  <p>JSON에서 <code>if</code>와 같은 조건문을 사용할 때는 따옴표를 조건문 외부에 배치해야 합니다.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

