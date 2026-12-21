---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: 연결 관리
description: 대부분의 앱에서는 특정 시나리오의 설정에 따라 Adobe Workfront Fusion이 지정된 제3자 서비스와 통신할 수 있는 연결을 만들어야 합니다.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 12%
---
# 연결 관리

연결은 Fusion이 애플리케이션에 액세스하는 데 사용하는 인증 및 권한을 나타냅니다. 각 애플리케이션에 대해 하나 이상의 연결을 만들 수 있으며 여러 모듈 또는 시나리오에서 동일한 연결을 사용할 수 있습니다.

연결 영역에서 이러한 연결을 관리할 수 있습니다.

연결에 대한 자세한 내용은 [연결 개요](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md)를 참조하십시오.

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
   <p>커넥터 기반(레거시): Workfront 제품군 외부 애플리케이션에 연결하려면 작업 자동화 및 통합을 위한 Workfront Fusion이 있어야 합니다 </p>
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

## 연결 보기 및 관리

연결 영역에서 모든 연결을 관리할 수 있습니다.

>[!NOTE]
>
>연결은 팀이 소유합니다. 찾고 있는 연결을 찾을 수 없는 경우 올바른 팀을 보고 있는지 확인하십시오.
>
>새 팀을 선택하려면 왼쪽 탐색에서 팀 이름을 클릭하고 새 팀을 선택합니다.

1. 연결 영역을 열려면 왼쪽 탐색에서 **연결** ![연결 아이콘](assets/connections-icon.png)을 클릭합니다.
1. 관리할 연결을 찾은 다음 해당 연결의 행에서 다음 단계 중 하나 이상을 수행합니다.
1. (선택 사항) **환경** 및 **유형** 드롭다운을 클릭하고 옵션을 선택하여 환경 및 연결 유형을 할당합니다.
1. (선택 사항) 연결에 대해 Workfront Fusion에 부여된 권한을 보려면 해당 연결에 대한 보기 아이콘 ![연결 권한 보기](assets/view-connection-permissions.png)를 클릭합니다.
1. (선택 사항) 연결 이름을 바꾸려면 연결 이름을 강조 표시하고 새 이름을 입력합니다.
1. (선택 사항) 암호, 클라이언트 암호 또는 자격 증명 모음 DNS와 같은 연결 설정을 변경하려면 연결 옆의 확인란을 선택한 다음 화면 아래쪽의 **편집**&#x200B;을 클릭합니다. 자세한 내용은 [연결 편집](#edit-a-connection)을 참조하세요.
1. (선택 사항) 연결을 다시 승인하려면 연결 옆에 있는 확인란을 선택한 다음 화면 하단 근처에 있는 **다시 승인**&#x200B;을 클릭합니다.
1. (선택 사항) 연결을 삭제하려면 연결 옆에 있는 확인란을 선택하고 화면 하단 근처에 있는 **삭제**&#x200B;를 클릭한 다음 **정말?**&#x200B;를 클릭합니다.
1. (선택 사항) 서비스에 대한 연결이 제대로 설정되었는지 확인하려면 연결 옆에 있는 확인란을 선택한 다음 화면 아래쪽의 **확인**&#x200B;을 클릭합니다.
1. (선택 사항) 이 연결을 사용하는 활성 시나리오를 보려면 연결 옆에 있는 확인란을 선택한 다음 **활성 시나리오 가져오기**&#x200B;를 클릭합니다. 그런 다음 활성 시나리오 목록에서 시나리오를 클릭하여 해당 시나리오로 이동할 수 있습니다.

## 연결 편집

* [연결 편집](#edit-a-connection-1)
* [편집, 재인증 또는 확인](#edit-reauthorize-or-verify)
* [문제 해결](#troubleshooting)

**편집** 작업을 사용하면 새 연결을 만들지 않고도 암호, 클라이언트 암호, 자격 증명 모음 DNS 또는 Workfront 인스턴스와 같은 기존 Veeva Vault, Adobe Workfront 또는 Workfront Planning 연결의 설정을 변경할 수 있습니다. 시나리오는 동일한 연결을 계속 사용하므로 아무것도 다시 매핑할 필요가 없습니다.

변경 사항은 Workfront Fusion에서 작동 여부를 확인한 후에만 저장됩니다. 새 값이 거부되면 아무것도 저장되지 않고 연결이 이전 설정으로 계속 작동합니다.

편집은 현재 다음 앱에 대한 연결에만 사용할 수 있습니다. 다른 앱에 대한 연결에는 편집 작업이 없습니다. 각 연결 유형에 대해 편집할 수 있는 필드는 다음을 참조하십시오.

* [Veeva Vault 연결 편집](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Workfront 연결 편집](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Workfront Planning 연결 편집](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### 연결 편집

>[!IMPORTANT]
>
>* 팀에서 연결을 보고 편집하려면 권한이 필요합니다. 이 권한이 없는 경우 편집 옵션이 표시되지 않습니다.
>* 이 프로세스를 시작하기 전에 새 필드 값을 준비하는 것이 좋습니다. 암호 유형 필드는 표시되지 않습니다. 양식에서 항상 비어 있으므로 다른 항목을 변경하는 경우에도 다시 입력해야 합니다.
>* 로그인 창을 여는 연결 유형의 경우 브라우저에서 Fusion을 위한 팝업을 허용합니다.

1. 팀의 **연결** 페이지를 엽니다.
1. 변경할 연결의 확인란을 선택합니다.

   작업 표시줄이 **편집**, **확인**, **재승인**, **활성 시나리오 가져오기** 및 **삭제** 옵션과 함께 화면 하단에 나타납니다.
1. **편집**&#x200B;을 클릭합니다.

   연결 이름을 제목으로 하는 양식이 열리고 변경할 수 있는 필드가 현재 값으로 채워집니다. 암호 및 암호 필드가 비어 있습니다.
1. (선택 사항) 고급 필드를 변경하려면 **고급 설정 표시**&#x200B;를 선택하십시오.
1. 값을 변경하고 빈 필수 암호를 다시 입력합니다.
1. **저장**&#x200B;을 클릭합니다.

   Fusion은 새 값과의 연결을 테스트합니다. 몇 초 정도 소요됩니다.
1. (조건부) 로그인 창이 나타나면 로그인하고 액세스를 승인합니다. 창이 닫히고 Fusion에서 연결을 테스트합니다.

   확인이 성공하면 양식이 닫히고 **편집** 옆에 녹색 확인 표시가 나타나고 목록이 새로 고쳐집니다. 새 설정이 저장되고 다음 실행의 모든 시나리오에서 사용됩니다.

   검사가 실패하면 양식이 열려 있는 상태로 유지되며 &quot;Accounts verify failed&quot; 또는 Veeva 또는 Adobe의 오류와 같은 이유를 보여 줍니다. 저장된 항목이 없습니다. 값을 수정하고 **저장**&#x200B;을 다시 클릭하거나 **닫기**&#x200B;를 클릭하여 이전 설정을 유지합니다.

>[!TIP]
>
>연결을 편집하기 전에 **활성 시나리오 가져오기**&#x200B;를 클릭하여 사용 중인 시나리오를 확인합니다. 편집은 이러한 시나리오를 변경하지 않지만 다음 실행에서 새 설정을 사용합니다.

### 편집, 재인증 또는 확인

| 액션 | 다음의 경우에 사용 | 기능 |
| --- | --- | --- |
| 편집 | 새 암호 또는 클라이언트 암호, 다른 자격 증명 모음 DNS 또는 프로필, 다른 Workfront 인스턴스 또는 레인 또는 다른 범위 등의 설정이 변경되었습니다. | 설정을 변경하고, 새 값을 확인하고, 확인에 성공한 경우에만 저장할 수 있습니다. |
| 재승인 | 설정이 여전히 올바르지만 인증이 만료되었거나 취소되었습니다. | 현재 설정으로 다시 로그인합니다. 아무 것도 변경할 수 없습니다. |
| 확인 | 연결이 작동하는지 여부만 알고 싶을 뿐입니다. | 현재 설정으로 연결을 테스트합니다. 아무 것도 변경되지 않았습니다. |

### 연결 편집 문제 해결

| 증상 | 원인 및 해결 방법 |
| --- | --- |
| 편집 옵션이 표시되지 않습니다. | 연결이 Veeva Vault, Adobe Workfront 또는 Workfront Planning용이 아니거나 이 팀에서 연결을 편집할 권한이 없습니다. |
| 양식에 &quot;이 연결에 구성할 내용이 없습니다.&quot;가 표시됩니다. | 연결 유형에 편집 가능한 필드가 없습니다. |
| 양식에는 &quot;계정 확인 실패&quot; 또는 Veeva 또는 Adobe의 오류가 표시됩니다 | 잘못된 암호나 비밀, 자격 증명 모음 DNS, 프로필, 인스턴스 이름 또는 레인과 같은 새 값이 거부되었습니다. 저장된 항목이 없습니다. 값을 수정하고 다시 저장합니다. |
| 로그인 연결을 위해 저장 을 클릭한 후에는 아무 일도 발생하지 않습니다 | 브라우저가 로그인 창을 차단했습니다. Fusion용 팝업을 허용하고 다시 저장합니다. |
| 완료하지 않고 로그인 창을 닫았습니다. | 저장된 항목이 없으며 연결은 이전 설정을 유지합니다. Fusion에서 변경되지 않은 연결을 테스트하므로 양식에서 연결이 확인되었다고 보고할 수 있습니다. 편집 을 다시 열어 변경 사항을 적용합니다. |
| 저장하는 데 몇 초 정도 소요됩니다 | 이는 예상되었습니다. Fusion은 저장하기 전에 새 값과의 연결을 테스트합니다. |

## 연결 갱신

Workfront Fusion은 일반적으로 특정 서비스에 대한 액세스 권한을 무제한으로 부여받습니다. 일부 애플리케이션은 일정 기간 후에 액세스 권한을 갱신해야 합니다. 이러한 경우 Workfront Fusion은 액세스 권한이 만료되기 직전에 이메일을 통해 사용자에게 알립니다.

연결을 갱신하려면:

1. 연결 영역을 열려면 왼쪽 탐색에서 **연결** ![연결 아이콘](assets/connections-icon.png)을 클릭합니다.
1. 갱신할 연결을 찾습니다.
1. 해당 연결의 행에서 연결 옆에 있는 확인란을 선택한 다음 화면 하단 근처에 있는 **재인증**&#x200B;을 클릭합니다.

## 리소스

* 환경 및 형식 등의 연결 메타데이터에 대한 자세한 내용은 [연결 메타데이터](/help/workfront-fusion/references/connections/connection-metadata.md)를 참조하십시오.
