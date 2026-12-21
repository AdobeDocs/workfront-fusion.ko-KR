---
title: Veeva Vault 모듈
description: Adobe Workfront Fusion 시나리오에서는 Veeva Vault를 사용하는 워크플로를 자동화하고 여러 타사 애플리케이션 및 서비스에 연결할 수 있습니다.
author: Becky
feature: Workfront Fusion
exl-id: 2ef967b6-0a69-4801-8574-5f17c9ce991d
TQID: 'https://experienceleague.adobe.com/pZThAMSHKt13YUQ3F3MABQiBmxH374XDZBRHElGj05s'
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
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '4612'
ht-degree: 13%
---
# Veeva Vault 모듈

Adobe Workfront Fusion 시나리오에서는 Veeva Vault를 사용하는 워크플로를 자동화하고 여러 타사 애플리케이션 및 서비스에 연결할 수 있습니다.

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
   <p>조직에 Workfront 자동화 및 통합이 포함되지 않은 Select 또는 Prime Workfront 패키지가 있는 경우 Adobe Workfront Fusion을 구매해야 합니다.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

이 테이블의 정보에 대한 자세한 내용은 [설명서의 액세스 요구 사항](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)을 참조하십시오.

Adobe Workfront Fusion 라이선스에 대한 자세한 내용은 [Adobe Workfront Fusion 라이선스](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)를 참조하십시오.

+++

## 전제 조건

Veeva Vault 모듈을 사용하려면 Veeva Vault 계정이 있어야 합니다.

## Veeva Vault 연결 제작 및 관리 {#connect-veeva-vault-to-workfront-fusion}

Veeva Vault 모듈 내에서 직접 Veeva Vault 계정에 연결할 수 있습니다. 연결을 만든 후 편집할 수 있습니다.

* [사용자 이름과 암호를 사용하여 Veeva Vault에 연결](#connect-to-veeva-vault-using-a-username-and-password)
* [OAuth2 인증을 사용하여 Veeva Vault에 연결](#connect-to-veeva-vault-using-oauth2-authentication)
* [Veeva Vault 연결 편집](#edit-a-veeva-vault-connection)

연결을 만들 때 암호를 사용할지 또는 OAuth2 인증을 사용할지 여부를 선택할 수 있습니다. 두 가지 OAuth2 연결 유형이 있습니다. 하나는 클라이언트 자격 증명 권한 부여 유형을 사용하고 다른 하나는 인증 코드 권한 부여 유형을 사용합니다.

### 사용자 이름과 암호를 사용하여 Veeva Vault에 연결

1. Veeva Vault 모듈에서 Connection 필드 옆에 있는 **추가**&#x200B;를 클릭합니다.
1. **연결 유형** 필드에서 `Veeva Username Password`을(를) 선택합니다.
1. 다음 필드를 입력합니다.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">연결 이름</td> 
       <td> <p>연결의 이름을 입력합니다.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">사용자 이름</td>
        <td>
          <p>Veeva Vault 계정의 사용자 이름을 입력합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">암호</td>
        <td>
          <p>Veeva Vault 계정의 암호를 입력합니다.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">자격 증명 모음 DNS</td> 
       <td>Veeva Vault DNS(도메인 이름)를 입력합니다.</p><p>Veeva Vault DNS를 찾으려면 Veeva Vault에 액세스하는 데 사용하는 URL을 검사합니다.</p>예를 들어 URL <code>https://my-dns.veevavault.com</code>에서 DNS는 <code>my-dns</code>입니다. 전체 URL을 입력할 필요는 없습니다.</td> 
      </tr> 
     </tbody> 
    </table>

1. 연결을 만들고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭합니다.

### OAuth2 인증을 사용하여 Veeva Vault에 연결

Veeva Vault에는 두 가지 OAuth2 연결 유형이 있습니다. 인증 요구 사항과 일치하는 연결 유형을 선택합니다.

* `Veeva Oauth 2`: 클라이언트 자격 증명 부여 유형을 사용합니다.
* `Veeva Oauth 2 (authorization code)`: 인증 코드 부여 형식을 사용합니다.

필드는 두 연결 유형에 대해 동일합니다.

1. Veeva Vault 모듈에서 Connection 필드 옆에 있는 **추가**&#x200B;를 클릭합니다.
1. **연결 유형** 필드에서 `Veeva Oauth 2` 또는 `Veeva Oauth 2 (authorization code)`을(를) 선택합니다.
1. 다음 필드를 입력합니다.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">연결 이름</td> 
       <td> <p>연결의 이름을 입력합니다.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader">인증 서버 공급자</td> 
       <td> <p>이 인증에 사용할 공급자를 선택하십시오.</p> 
       <p><b>참고:</b> Azure을 인증 서버 공급자로 선택하면 Veeva Vault에서 Azure AD 클라이언트 자격 증명을 사용합니다.</p>
       </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Ping 호스트</td> 
       <td> <p>PingFederate를 사용하는 경우 ping 호스트를 입력합니다.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">범위</td>
        <td>
          <p>이 연결의 범위를 입력합니다. 범위의 형식은 <code>{Application ID URI}/.default</code>이어야 합니다. 애플리케이션 ID URI는 권한을 노출하는 리소스 또는 앱에 속해야 합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">임차인 ID</td>
        <td>
          <p>인증 서버 공급자에 Azure AD/Microsoft Entra ID를 사용하는 경우 이 연결에 대한 테넌트 ID를 입력합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">클라이언트 ID</td>
        <td>
          <p>이 연결에 사용할 Veeva Vault 응용 프로그램의 클라이언트 ID를 입력합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">클라이언트 암호</td>
        <td>
          <p>이 연결에 사용할 Veeva Vault 응용 프로그램의 클라이언트 암호를 입력합니다.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">프로필 ID</td>
        <td>
          <p>OAuth2 / Open ID Connect 프로필의 ID를 입력합니다.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">자격 증명 모음 DNS</td> 
       <td>Veeva Vault DNS(도메인 이름)를 입력합니다.</p><p>Veeva Vault DNS를 찾으려면 Veeva Vault에 액세스하는 데 사용하는 URL을 검사합니다.</p>예를 들어 URL <code>https://my-dns.veevavault.com</code>에서 DNS는 <code>my-dns.veevavault.com</code>입니다. </td> 
      </tr> 
      <tr>
        <td role="rowheader">세션 만료 시간(분)</td>
        <td>
          <p>세션의 만료 시간을 분 단위로 입력합니다.</p>
        </td>
      </tr>
     </tbody> 
    </table>

1. 연결을 만들고 모듈로 돌아가려면 **[!UICONTROL 계속]**&#x200B;을 클릭합니다.


### Veeva Vault 연결 편집

새 연결을 만들지 않고 기존 Veeva Vault 연결의 설정을 변경할 수 있습니다. 시나리오에서는 동일한 연결을 계속 사용합니다.

| 연결 유형 | 편집할 수 있는 필드 | 새 값 확인 방법 |
| --- | --- | --- |
| Veeva 사용자 이름 암호 | 사용자 이름, 암호, 자격 증명 모음 DNS | 새 값으로 자격 증명 모음에 로그인합니다. 로그인 창이 열리지 않습니다. |
| Veeva Oauth 2 | 클라이언트 ID, 클라이언트 암호, 프로필 ID, 자격 증명 모음 DNS. 고급: 세션 만료 시간(분) | 새 값이 있는 새 세션을 요청합니다. 로그인 창이 열리지 않습니다. |
| Veeva Oauth 2 (인증 코드) | 클라이언트 ID, 클라이언트 암호, 프로필 ID, 자격 증명 모음 DNS. 고급: 세션 만료 시간(분) | 새 설정으로 ID 공급자에 로그인할 수 있는 로그인 창을 엽니다. |

>[!NOTE]
>
>편집 양식에서 Veeva 암호 및 Veeva 클라이언트 암호 필드는 항상 비어 있습니다. 다른 항목을 변경하더라도 다시 입력해야 합니다.

연결을 편집하는 단계는 연결 관리 문서에서 [연결 편집](/help/workfront-fusion/create-scenarios/connect-to-apps/manage-connections.md#edit-a-connection)을 참조하십시오.

## Veeva Vault 모듈 및 해당 필드

Veeva Vault 모듈을 구성하면 Workfront Fusion에 아래 나열된 필드가 표시됩니다. 앱 또는 서비스의 액세스 수준과 같은 요소에 따라 추가 Veeva Vault 필드가 표시될 수 있습니다. 모듈의 굵은 글씨 제목은 필수 필드를 나타냅니다.

필드 또는 함수 위에 있는 맵 버튼을 보면 해당 필드의 변수와 함수를 설정하는 데 사용할 수 있습니다. 자세한 내용은 [한 모듈에서 다른 모듈로 정보 매핑](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)을 참조하십시오.

![토글 매핑](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [문서](#document)
* [오브젝트](#object)
* [다중 파일 추출](#multi-file-extract)
* [다중 파일 로드](#multi-file-load)
* [파일 스테이징](#file-staging)
* [기타](#other)

### 문서

* [단일 문서 만들기](#create-a-single-document)
* [단일 문서 관계 만들기](#create-a-single-document-relationship)
* [여러 주석 만들기](#create-multiple-annotations)
* [여러 문서 만들기](#create-multiple-documents)
* [여러 문서 관계 만들기](#create-multiple-document-relationships)
* [단일 문서 삭제](#delete-a-single-document)
* [단일 문서 관계 삭제](#delete-a-single-document-relationship)
* [여러 주석 삭제](#delete-multiple-annotations)
* [여러 문서 관계 삭제](#delete-multiple-document-relationships)
* [파일 다운로드](#download-file)
* [문서 내보내기](#export-documents)
* [단일 문서 가져오기](#get-a-single-document)
* [문서 주석 가져오기](#get-document-annotations)
* [문서 관계 가져오기](#get-document-relationships)
* [사용자 작업 시작](#initiate-user-action)
* [문서 나열](#list-documents)
* [문서 내보내기 결과 가져오기](#retrieve-document-export-results)
* [단일 문서 업데이트](#update-a-single-document)
* [여러 주석 업데이트](#update-multiple-annotations)
* [여러 문서 업데이트](#update-multiple-documents)

#### 단일 문서 만들기

이 모듈은 단일 문서, 바인더 또는 템플릿을 만듭니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 바인더 또는 템플릿을 만들지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>필드 선택</p> </td> 
   <td> <p>데이터를 입력할 필드를 선택한 다음 해당 필드에 데이터를 입력합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 단일 문서 관계 만들기

이 작업 모듈은 두 문서 간의 관계를 만듭니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>문서 ID</p> </td> 
   <td> <p>관계를 시작하려는 문서의 ID를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>버전</p> </td> 
   <td> <p>관계를 만들 버전의 ID를 선택하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>대상 문서 ID</p> </td> 
   <td> <p>관계가 가리키는 문서의 ID를 입력합니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Target 주요 버전</p> </td> 
   <td> <p>대상 문서의 주요 버전을 입력합니다. 이것은 포인트 앞의 숫자이다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>대상 부 버전</p> </td> 
   <td> <p>대상 문서의 주요 버전을 입력합니다. 포인트 뒤에 있는 번호입니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>관계 유형</p> </td> 
   <td> <p>만들려는 관계 유형을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### 여러 주석 만들기

이 작업 모듈에서는 최대 500개의 주석을 만들 수 있습니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>주석</p> </td> 
   <td> <p>추가할 각 주석에 대해 <b>항목 추가</b>를 클릭하고 이 문서의 <a href="#annotation-fields" class="MCXref xref">주석 필드</a>에 설명된 데이터를 입력하십시오.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### 주석 필드

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">주석 유형 </td> 
   <td> <p>생성할 주석 유형을 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>이 주석에 사용할 플레이마크 유형을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>페이지 번호</p> </td> 
   <td> <p>이 주석을 표시할 페이지 번호를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>X 좌표</p> </td> 
   <td> <p>플레이스마크의 X 좌표를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Y 좌표</p> </td> 
   <td> <p>플레이스마크의 Y 좌표를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>폭</p> </td> 
   <td> <p>플레이스마크 폭을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>높이</p> </td> 
   <td> <p>플레이마크 높이를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>스타일</p> </td> 
   <td> <p>플레이마크 스타일을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>참조</p> </td> 
   <td> <p>참조를 사용하면 주석이 외부 소스를 참조할 수 있습니다. 주석에 추가할 각 참조에 대해 <b>항목 추가</b>를 클릭하고 참조의 유형, 문서 버전 ID 및 주석을 입력합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>필드 선택</p> </td> 
   <td> <p>값을 제공할 필드를 선택한 다음 각 필드에 값을 입력합니다. 사용 가능한 필드는 주석 유형에 따라 다릅니다.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### 여러 문서 만들기

이 모듈은 CSV 파일을 사용하여 여러 문서 또는 템플릿을 만듭니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>템플릿을 작성할지 문서를 작성할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>파일 데이터</p> </td> 
   <td> <p>문서를 만드는 데 사용할 CSV 파일을 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 여러 문서 관계 만들기

이 작업 모듈은 여러 문서 관계를 구성합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>입력 유형</p> </td> 
   <td> <p>이러한 관계를 만들기 위해 제공하는 입력 유형을 선택합니다.</p> <ul><li>CSV로 내보내기</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>파일 데이터</p> </td> 
   <td> <p>CSV 파일을 사용하는 경우 CSV 파일 데이터를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>관계 데이터</p> </td> 
   <td> <p>JSON을 사용하는 경우 추가할 각 관계에 대해 <b>항목 추가</b>를 클릭하고 이 문서의 <a href="#relationship-fields" class="MCXref xref">관계 필드</a>에 설명된 데이터를 채우십시오.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### 관계 필드

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Source 문서 ID </td> 
   <td> <p>관계를 시작하려는 문서의 ID를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Source 메이저 버전</p> </td> 
   <td> <p>소스 문서의 주요 버전을 입력합니다. 이것은 포인트 앞의 숫자이다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Source 부 버전</p> </td> 
   <td> <p>소스 문서의 주요 버전을 입력합니다. 포인트 뒤에 있는 번호입니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>대상 문서 ID</p> </td> 
   <td> <p>관계가 가리키는 문서의 ID를 입력합니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Target 주요 버전</p> </td> 
   <td> <p>대상 문서의 주요 버전을 입력합니다. 이것은 포인트 앞의 숫자이다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>대상 부 버전</p> </td> 
   <td> <p>대상 문서의 주요 버전을 입력합니다. 포인트 뒤에 있는 번호입니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>관계 유형</p> </td> 
   <td> <p>만들려는 관계 유형을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### 단일 문서 삭제

이 모듈은 단일 문서, 바인더 또는 템플릿을 삭제합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 바인더 또는 템플릿 중 어떤 것을 삭제할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 ID / 바인더 ID / 템플릿 이름</p> </td> 
   <td> <p>삭제할 항목을 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 단일 문서 관계 삭제

이 작업 모듈은 문서에서 관계를 삭제합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>문서 ID</p> </td> 
   <td> <p>삭제하려는 관계에 대한 소스 문서의 ID를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>버전</p> </td> 
   <td> <p>관계를 삭제할 버전의 ID를 선택하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>관계 ID</p> </td> 
   <td> <p>삭제하려는 관계의 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 여러 주석 삭제

이 작업 모듈은 주석을 삭제합니다. 사용자는 Veeva Vault에서 주석을 삭제할 권한이 있어야 합니다. 최대 500개의 주석을 삭제할 수 있습니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>주석</p> </td> 
   <td> <p>삭제할 각 주석에 대해 <b>항목 추가</b>를 클릭하고 다음 필드를 입력하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID</p> </td> 
   <td> <p>삭제할 주석의 ID를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 버전 ID</p> </td> 
   <td> <p>삭제할 주석이 포함된 문서 버전 번호를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 여러 문서 관계 삭제

이 작업 모듈은 여러 문서에서 관계를 삭제합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>입력 유형</p> </td> 
   <td> <p>이러한 관계를 삭제하기 위해 제공하는 입력 유형을 선택합니다.</p> <ul><li>CSV로 내보내기</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>파일 데이터</p> </td> 
   <td> <p>CSV 파일을 사용하는 경우 CSV 파일 데이터를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>관계 데이터</p> </td> 
   <td> <p>JSON을 사용하는 경우 추가할 각 관계에 대해 <b>항목 추가</b>를 클릭하고 관계 ID를 입력하십시오.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### 파일 다운로드

이 모듈은 Veeva Vault에서 문서, 문서 버전 또는 템플릿을 다운로드합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서 또는 템플릿을 다운로드할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>다운로드 유형</p> </td> 
   <td> <p>문서 또는 문서 버전을 다운로드할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 ID / 템플릿 이름</p> </td> 
   <td> <p>다운로드할 템플릿의 이름 또는 문서 ID를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 체크 아웃</p> </td> 
   <td> <p>문서를 다운로드하는 경우 다운로드하기 전에 문서를 체크 아웃하려면 이 옵션을 활성화합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>버전</p> </td> 
   <td> <p>문서 버전을 다운로드하는 경우 다운로드할 버전을 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 문서 내보내기

이 모듈은 소스, 렌디션 및 텍스트를 포함하여 사용자가 지정하는 문서를 내보냅니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 바인더 또는 템플릿 중 어떤 것을 삭제할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>소스</p> </td> 
   <td> <p>내보내기에 소스 파일을 포함하려면 이 옵션을 활성화합니다.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>표현물</p> </td> 
   <td> <p>내보내기에 변환 파일을 포함하려면 이 옵션을 활성화합니다.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>모든 버전</p> </td> 
   <td> <p>내보내기에 문서 파일의 모든 버전을 포함하려면 이 옵션을 활성화합니다.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>텍스트</p> </td> 
   <td> <p>내보내기에 소스 문서 텍스트를 포함하려면 이 옵션을 활성화합니다.</p></td> 
  </tr> 
 </tbody> 
</table>

#### 단일 문서 가져오기

이 모듈은 단일 문서, 바인더 또는 템플릿에 대한 메타데이터를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 바인더 또는 템플릿에 대한 데이터를 검색할지 여부를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 ID / 바인더 ID / 템플릿 이름</p> </td> 
   <td> <p>데이터를 검색할 필드를 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 문서 주석 가져오기

이 모듈은 특정 문서 버전에서 주석을 검색합니다. 모든 주석을 읽어들이거나 특정 주석 유형만 읽어들이도록 선택할 수 있습니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>문서 ID</p> </td> 
   <td> <p>주석을 검색할 문서를 선택하거나 매핑합니다. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>버전</p> </td> 
   <td> <p>주석을 검색할 버전의 ID를 선택하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">반환된 최대 주석 수</td> 
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 주석 수를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 문서 관계 가져오기

이 모듈은 문서에 대한 모든 관계를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>문서 ID</p> </td> 
   <td> <p>관계를 검색할 문서를 선택하거나 매핑합니다. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>버전</p> </td> 
   <td> <p>관계를 검색할 버전의 ID를 선택하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">반환된 최대 관계 수</td> 
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 관계 수를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 사용자 작업 시작

이 모듈은 검토를 위해 문서를 보내거나 문서 상태를 변경하는 등의 문서 및 바인더에 대한 작업을 시작합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서 또는 바인더에 대해 작업을 수행할지 여부를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서/바인더</p> </td> 
   <td> <p>작업을 수행할 문서 또는 바인더를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>문서 버전/바인더 버전</p> </td> 
   <td> <p>작업을 수행할 문서 또는 바인더를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>액션</p> </td> 
   <td> <p>문서 또는 바인더에서 수행할 작업을 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 문서 나열

이 모듈에는 선택한 유형의 모든 문서가 나열됩니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 바인더 또는 템플릿 나열 여부를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">반환된 최대 결과 수</td> 
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 문서 내보내기 결과 가져오기

이 모듈은 이전에 요청한 문서 내보내기의 결과를 반환합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>작업 ID</p> </td> 
   <td> <p>결과를 반환할 작업의 ID를 입력하거나 매핑합니다. </p> </td> 
  </tr> 
  </tbody> 
</table>

#### 여러 주석 업데이트

이 작업 모듈은 최대 500개의 주석을 업데이트합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>주석</p> </td> 
   <td> <p>업데이트할 각 주석에 대해 <b>항목 추가</b>를 클릭하고 이 문서의 <a href="#annotation-fields" class="MCXref xref">주석 필드</a>에 설명된 데이터를 채우십시오.</p> </td> 
  </tr> 
  </tbody> 
</table>

#### 여러 문서 업데이트

이 모듈은 CSV 파일을 사용하여 여러 문서 또는 템플릿을 업데이트합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>템플릿을 만들지 문서를 만들지 선택합니다</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>파일 데이터</p> </td> 
   <td> <p>문서를 만드는 데 사용할 CSV 파일을 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 단일 문서 업데이트

이 모듈은 단일 문서, 바인더 또는 템플릿을 업데이트합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>문서, 문서 버전, 바인더 또는 템플릿을 만들지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID / 이름</p> </td> 
   <td> <p>템플릿을 업데이트하는 경우 템플릿의 새 이름을 입력합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>새 템플릿 이름</p> </td> 
   <td> <p>업데이트할 개체의 ID 또는 이름을 입력하거나 매핑합니다.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader">  <p>필드 선택</p> </td> 
   <td> <p>데이터를 입력할 필드를 선택한 다음 해당 필드에 데이터를 입력합니다.</td> 
  </tr> 
 </tbody> 
</table>

### 오브젝트

* [단일 개체 레코드 만들기](#create-a-single-object-record)
* [단일 개체 레코드 삭제](#delete-a-single-object-record)
* [단일 개체 가져오기](#get-a-single-object)
* [목록 개체 레코드](#list-objects-records)
* [단일 개체 레코드 업데이트](#update-a-single-object-record)

#### 단일 개체 레코드 만들기

이 모듈은 단일 객체 레코드를 생성, 복사 또는 딥 복사합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>레코드를 만들거나 복사할지 또는 레코드를 딥 복사할지 여부를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">마이그레이션 모드</td> 
   <td>레코드를 만들거나 복사하는 경우, 이 옵션을 사용하여 초기 상태가 아닌 최소한의 유효성 검사로 개체 레코드를 만들거나 업데이트하고, 비활성 레코드를 만들고, <code>createdby_v</code>과 같은 표준 및 시스템 관리 필드를 설정합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">트리거 없음</td> 
   <td>true로 설정하고 마이그레이션 모드가 활성화되면 모듈은 모든 시스템, 표준, 사용자 지정 SDK 트리거 및 작업 트리거를 건너뜁니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">오브젝트 이름</td> 
   <td><code>product__v</code>, <code>country__v</code> 또는 <code>custom_object__c</code>과(와) 같은 개체 이름__v 필드 값을 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 ID</td> 
   <td>레코드를 완전히 복사하는 경우 복사할 레코드를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 필드</td> 
   <td>레코드를 완전히 복사하는 경우 값을 제공할 필드를 선택한 다음 해당 값을 제공합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 단일 개체 레코드 삭제

이 모듈은 단일 객체 레코드를 삭제하거나 계단식으로 삭제합니다. 레코드를 계단식으로 삭제하면 레코드와 모든 하위 개체가 삭제됩니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>레코드를 삭제할지 아니면 레코드를 계단식으로 삭제할지 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">오브젝트 이름</td> 
   <td>삭제할 객체를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 ID</td> 
   <td>삭제할 레코드의 ID를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">외부 ID</td> 
   <td>레코드 ID 대신 이 사용자 정의 문서 외부 ID를 사용할 수 있습니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 단일 개체 가져오기

이 모듈은 저장소의 특정 개체 레코드에 구성된 메타데이터를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">오브젝트 이름</td> 
   <td>메타데이터를 검색할 개체를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 ID</td> 
   <td>메타데이터를 검색할 레코드의 ID를 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 목록 개체 레코드

이 모듈은 인증된 저장소의 모든 저장소 개체를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>현지화된 레이블 검색</p> </td> 
   <td> <p>레이블 및 label_plural 객체 필드에 대한 현지화된(번역된) 문자열을 검색하려면 예를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">반환된 최대 결과 수</td> 
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

<!--#### Update a single object record-->

이 모듈은 기존 개체 레코드의 필드를 업데이트합니다.

이 모듈은 단일 객체 레코드를 생성, 복사 또는 딥 복사합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>레코드를 만들거나 복사할지 또는 레코드를 딥 복사할지 여부를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">마이그레이션 모드</td> 
   <td>이 옵션을 활성화하면 초기 상태가 아닌 최소한의 유효성 검사로 개체 레코드를 만들거나 업데이트하고, 비활성 레코드를 만들고, <code>createdby_v</code>과 같은 표준 및 시스템 관리 필드를 설정할 수 있습니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">트리거 없음</td> 
   <td>마이그레이션 모드가 활성화되면 모든 시스템, 표준, 사용자 지정 SDK 트리거 및 작업 트리거를 무시하도록 이 옵션을 활성화할 수 있습니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">오브젝트 이름</td> 
   <td><code>product__v</code>, <code>country__v</code> 또는 <code>custom_object__c</code>과(와) 같은 개체 이름__v 필드 값을 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 ID</td> 
   <td>업데이트할 레코드의 ID를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">주/도</td> 
   <td><code>X-VaultAPI-MigrationMode</code>이(가) true로 설정된 경우 레코드의 라이프사이클 상태를 지정하십시오.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">상태 레이블</td> 
   <td><code>X-VaultAPI-MigrationMode</code>이(가) true로 설정된 경우 레코드의 라이프사이클 상태 유형을 지정하십시오. <code>base:object_lifecycle:</code> 형식 다음에 개체 상태 형식을 사용하십시오.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">레코드 필드</td> 
   <td>레코드를 완전히 복사하는 경우 값을 제공할 필드를 선택한 다음 해당 값을 제공합니다.</td> 
  </tr> 
 </tbody> 
</table>

### 다중 파일 추출

* [여러 파일 추출](#extract-multiple-files)
* [추출 결과 검색](#retrieve-extract-results)

#### 여러 파일 추출

이 작업 모듈은 하나 이상의 데이터 파일을 추출하는 로더 작업을 생성합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">데이터 파일</td> 
   <td>추출하려는 각 파일에 대해 <b>항목 추가</b>를 클릭하고 다음을 입력하십시오.
   <ul>
   <li>오브젝트 유형</li>
   <li>VQL 기준(선택 사항): 특정 기준을 충족하는 파일만 포함하도록 데이터 세트를 필터링하려면 저장소 쿼리 언어(VQL)에 기준을 입력합니다.</li>
   </ul>
    </td> 
  </tr> 
 </tbody> 
</table>

#### 추출 결과 검색

이 작업 모듈은 지정된 추출 요청의 결과를 검색합니다.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>작업 ID</p> </td> 
   <td> <p>결과를 검색할 작업을 입력하거나 매핑합니다. 데이터 파일 추출 모듈에서 매핑할 수 있습니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">작업 ID</td> 
   <td> <p>결과를 검색할 작업을 입력하거나 매핑합니다. 데이터 파일 추출 모듈에서 매핑할 수 있습니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

### 다중 파일 로드

* [여러 파일 로드](#load-multiple-files)
* [로그 결과 검색](#retrieve-log-results)

#### 여러 파일 로드

이 모듈은 로더 작업을 생성하고 데이터 파일 세트를 로드합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">파일</td> 
   <td>이 작업에서 사용할 CSV 파일에 파일 경로를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">주문</td> 
   <td>파일 목록의 순서를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">트리거 없음</td> 
   <td>레코드 또는 문서 트리거를 무시하려면 예를 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 로그 결과 검색

이 작업 모듈은 로더 작업 결과의 로그를 검색합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>작업 ID</p> </td> 
   <td> <p>결과를 검색할 작업을 입력하거나 매핑합니다. 데이터 파일 로드 모듈에서 매핑할 수 있습니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">작업 ID</td> 
   <td> <p>결과를 검색할 작업을 입력하거나 매핑합니다. 데이터 파일 로드 모듈에서 매핑할 수 있습니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">유형</td> 
   <td> <p>성공한 작업을 검색할지 실패한 작업을 검색할지 선택합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

### 파일 스테이징

#### 경로의 목록 항목

이 모듈은 지정된 경로에 대한 파일 및 폴더 목록을 반환합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">홈 디렉터리 선택</td> 
   <td>항목을 나열할 홈 디렉터리를 선택합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">주문</td> 
   <td>파일 목록의 순서를 입력하거나 매핑합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">트리거 없음</td> 
   <td>레코드 또는 문서 트리거를 무시하려면 예를 선택합니다.</td> 
  </tr> 
 </tbody> 
</table>

### 기타

* [사용자 지정 API 호출 만들기](#make-a-custom-api-call)
* [사용자 지정 API 호출 만들기(이전)](#make-a-custom-api-call-legacy)
* [VQL 쿼리 만들기](#make-a-vql-query)
* [로그 읽기](#read-logs)

#### 사용자 지정 API 호출 만들기

이 작업 모듈은 Veeva Vault API에 대한 사용자 정의 호출을 수행합니다. 여러 요청 본문 유형을 지원합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결</td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td><code>baseurl/api/v</code>과 관련된 경로를 입력합니다.  예: <code>/objects/documents</code>. <code>baseurl/api/v/</code>은(는) 이미 포함되어 있으므로 포함하지 마십시오.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">메서드</td> 
   <td> <p>API 호출을 구성하는 데 필요한 HTTP 요청 메서드를 선택합니다. 자세한 내용은 <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP 요청 메서드</a>를 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">헤더</td> 
   <td> <p>표준 JSON 오브젝트 형태로 요청의 헤더를 추가합니다.</p> <p>예: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion은 사용자에게 권한 부여 헤더를 추가합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">쿼리 문자열</td> 
   <td> <p>표준 JSON 오브젝트 형식으로 API 호출에 대한 쿼리를 추가합니다.</p> <p>예: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">본문 유형</td> 
   <td> <p>요청과 함께 보낼 본문 유형을 선택합니다.</p>
     <ul>
       <li><code>urlencoded</code></li>
       <li><code>multipart_form_data</code></li>
       <li><code>raw</code></li>
       <li><code>binary</code></li>
     </ul>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">콘텐츠 요청</td> 
   <td> <p>원시 또는 이진 본문 유형을 사용하는 경우 API 호출에 대한 본문 컨텐츠를 입력하거나 매핑합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">필드</td> 
   <td> <p>데이터를 추가할 각 필드에 대해 urlencoded 또는 multipart 양식 데이터 본문 형식 또는 binary 본문 형식을 사용하는 경우 <b>항목 추가</b>를 클릭하고 필드의 키와 값을 입력합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### 사용자 지정 API 호출 만들기(이전)

이 작업 모듈은 Veeva Vault API에 대한 사용자 정의 호출을 수행합니다. 이 모듈은 `raw` 본문 형식만 지원합니다. 다른 본문 형식을 사용하려면 [사용자 지정 API 호출 만들기](#make-a-custom-api-call) 모듈을 사용하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결</td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td><code>baseurl/api/v</code>과 관련된 경로를 입력합니다.  예: <code>/objects/documents</code>. <code>baseurl/api/v/</code>은(는) 이미 포함되어 있으므로 포함하지 마십시오.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">메서드</td> 
   <td> <p>API 호출을 구성하는 데 필요한 HTTP 요청 메서드를 선택합니다. 자세한 내용은 <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP 요청 메서드</a>를 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">헤더</td> 
   <td> <p>표준 JSON 오브젝트 형태로 요청의 헤더를 추가합니다.</p> <p>예: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion은 사용자에게 권한 부여 헤더를 추가합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">쿼리 문자열</td> 
   <td> <p>표준 JSON 오브젝트 형식으로 API 호출에 대한 쿼리를 추가합니다.</p> <p>예: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">본문</td> 
   <td> <p>표준 JSON 오브젝트 형식으로 API 호출에 대한 본문 콘텐츠를 추가합니다.</p> <p>메모:  <p>JSON에서 <code>if</code>와 같은 조건문을 사용할 때는 따옴표를 조건문 외부에 배치해야 합니다.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### VQL 쿼리 만들기

이 모듈은 VQL(저장소 쿼리 언어)을 사용하여 쿼리를 만듭니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>유형</p> </td> 
   <td> <p>템플릿을 만들지 문서를 만들지 선택합니다</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>파일 데이터</p> </td> 
   <td> <p>문서를 만드는 데 사용할 CSV 파일을 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>

#### 로그 읽기

이 모듈은 감사 추적에서 데이터를 반환합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">연결 </td> 
   <td> <p>Veeva Vault 계정을 Workfront Fusion에 연결하는 방법에 대한 지침은 이 문서의 <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Veeva Vault를 Workfront Fusion에 연결</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>감사 유형</p> </td> 
   <td> <p>데이터를 검색할 감사 유형을 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>시작 일자</p> </td> 
   <td> <p>검색할 감사의 시작 날짜를 입력하거나 매핑합니다.</p><p>지원되는 날짜 및 시간 형식 목록은 <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">유형 강제 변환</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>종료 일자</p> </td> 
   <td> <p>검색할 감사의 종료 날짜를 입력하거나 매핑합니다.</p><p>지원되는 날짜 및 시간 형식 목록은 <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">유형 강제 변환</a>을 참조하십시오.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>결과 URL </p> </td> 
   <td> <p>결과의 CSV를 다운로드할 URL을 가져오려면 CSV를 선택합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">반환된 최대 결과 수</td> 
   <td>각 시나리오 실행 주기 동안 모듈이 반환할 최대 레코드 수를 입력하거나 매핑합니다.</td> 
  </tr> 
 </tbody> 
</table>
