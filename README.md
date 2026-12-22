# 애착 프런트엔드

반려동물 용품을 사고, 반려동물의 일상을 공유하는 오픈마켓입니다. **구매자 웹**은 모바일 화면을 기준으로 만들었습니다. **셀러센터**와 **관리자 웹**은 상품·주문 목록을 보면서 상세 정보를 열고 처리하는 데 맞췄습니다.

AI·SW마에스트로 17기 · 2026.04–11 · 3인 팀 · [백엔드](https://github.com/SOMEHOW-VVORKING/aechak_be) · [AI 상품 검수](https://github.com/SOMEHOW-VVORKING/aechak_ai)

[구매자 웹](#구매자-웹) · [셀러센터](#셀러센터) · [관리자 웹](#관리자-웹) · [설계와 구현](#설계와-구현) · [로컬 실행](#로컬-실행)

## 화면

| 쇼핑 홈 | 내 반려동물과 비슷한 조건의 리뷰 | 판매자별 주문 상태 | 반려동물 SNS |
|---|---|---|---|
| ![쇼핑 홈](docs/readme/buyer-home.webp) | ![내 반려동물과 비슷한 조건의 리뷰](docs/readme/buyer-review-summary.webp) | ![판매자별 주문 상태](docs/readme/buyer-orders.webp) | ![반려동물 SNS](docs/readme/buyer-sns-feed.webp) |

| 셀러의 처리 대기 업무 | 운영자가 검토하는 이의 제기 |
|---|---|
| ![셀러의 처리 대기 업무](docs/readme/seller-dashboard.webp) | ![운영자가 검토하는 이의 제기](docs/readme/admin-ai-queue.webp) |

위 화면과 아래 기능별 캡처는 가상 계정으로 로컬에서 촬영했습니다. 로그인·결제와 모델 호출에는 대역을 사용했습니다. 아래 14개 항목을 펼치면 구매자 84장, 셀러 36장, 관리자 34장을 볼 수 있습니다. [사진 출처](docs/readme/image-credits.md)

| 한 상품이 판매되기까지 | 셀러센터 | 관리자 웹 | 구매자 웹 |
|---|---|---|---|
| 입점 | 사업자 유형 선택·서류 제출 | 심사·승인·반려 | 승인된 판매자의 상품 탐색 |
| 상품 검수 | 초안 작성·문구 수정·이의 제기 | 위반 근거 확인·재검수 추적 | 판매 가능한 상품의 옵션과 후기 비교 |
| 주문과 배송 | 발주 확인·송장 등록 | 발송 지연 조회·독촉 | 여러 판매자의 상품을 결제하고 배송 추적 |
| 수령 이후 | 회수·재배송·정산 조회 | 분쟁 개입·환불 상태 확인 | 구매확정·리뷰 또는 반품·교환 신청 |

## 구매자 웹

### 가입과 상품 탐색

회원은 반려동물과 배송지를 등록하고 구매 이력을 관리합니다. 로그인 전에도 마켓과 상품 상세를 둘러볼 수 있습니다. 찜이나 장바구니처럼 계정이 필요한 동작에서 로그인을 안내합니다.

<details>
<summary>가입과 상품 탐색 화면 12장 보기</summary>

| 로그인 | 약관 선택 | 닉네임 확인 | 비회원 안내 |
|---|---|---|---|
| ![로그인](docs/readme/buyer/onboarding-login.webp) | ![약관 선택](docs/readme/buyer/onboarding-terms-all-agreed.webp) | ![닉네임 확인](docs/readme/buyer/onboarding-nickname-available.webp) | ![비회원 안내](docs/readme/buyer/home-market-guest-login-gate.webp) |

| 쇼핑 홈 | 마켓 | 카테고리 | 최근 검색 |
|---|---|---|---|
| ![쇼핑 홈](docs/readme/buyer-home.webp) | ![마켓](docs/readme/buyer/home-market.webp) | ![카테고리](docs/readme/buyer/home-market-subcategory.webp) | ![최근 검색](docs/readme/buyer/search-search.webp) |

| 통합 검색 | 상세 필터 | 가격 범위 | 찜 목록 |
|---|---|---|---|
| ![통합 검색](docs/readme/buyer/search-results-all.webp) | ![상세 필터](docs/readme/buyer/search-results-market-filter-sheet.webp) | ![가격 범위](docs/readme/buyer/search-results-market-price-sheet.webp) | ![찜 목록](docs/readme/buyer/wishlist-wishlist.webp) |

</details>

### 상품을 고르고 결제하기

옵션에 따라 추가 금액과 수량이 바뀝니다. 장바구니에서는 판매자별로 묶인 상품을 골라 주문합니다. 한 번에 결제한 주문도 판매자별로 배송 상태를 따로 추적합니다.

<details>
<summary>상품을 고르고 결제하기 화면 12장 보기</summary>

| 상품 상세 | 옵션과 추가금 | 장바구니 | 주문서 |
|---|---|---|---|
| ![상품 상세](docs/readme/buyer/product-detail.webp) | ![옵션과 추가금](docs/readme/buyer/product-option-sheet-surcharge-quantity.webp) | ![장바구니](docs/readme/buyer/cart-checkout-cart.webp) | ![주문서](docs/readme/buyer/cart-checkout-checkout.webp) |

| 리뷰 요약 | 사진 확대 | 상품 문의 | 상품 신고 |
|---|---|---|---|
| ![리뷰 요약](docs/readme/buyer-review-summary.webp) | ![사진 확대](docs/readme/buyer/product-detail-review-photo-lightbox.webp) | ![상품 문의](docs/readme/buyer/inquiries-product-inquiries.webp) | ![상품 신고](docs/readme/buyer/product-report-reason-selected.webp) |

| 적립금 사용 | 결제 동의 | 결제 이어가기 | 결제 완료 |
|---|---|---|---|
| ![적립금 사용](docs/readme/buyer/cart-checkout-checkout-points-all.webp) | ![결제 동의](docs/readme/buyer/cart-checkout-checkout-agreed.webp) | ![결제 이어가기](docs/readme/buyer/cart-checkout-cart-pending-payment-banner.webp) | ![결제 완료](docs/readme/buyer/cart-checkout-payment-result-success.webp) |

</details>

### 배송과 클레임

주문 상세에는 현재 단계에서 할 수 있는 일만 표시합니다. 같은 결제에 속한 다른 판매자 주문도 찾아갈 수 있습니다. 발송 전 취소와 수령 후 반품·교환은 신청 사유와 후속 처리가 다릅니다.

<details>
<summary>배송과 클레임 화면 12장 보기</summary>

| 주문 내역 | 묶음 결제 | 배송 중 | 구매확정 |
|---|---|---|---|
| ![주문 내역](docs/readme/buyer-orders.webp) | ![묶음 결제](docs/readme/buyer/orders-detail-multi-seller-siblings.webp) | ![배송 중](docs/readme/buyer/orders-detail-shipping.webp) | ![구매확정](docs/readme/buyer/orders-detail-confirm-dialog.webp) |

| 취소 상품 선택 | 반품 신청 | 교환 신청 | 신청 철회 |
|---|---|---|---|
| ![취소 상품 선택](docs/readme/buyer/claims-cancel-form-item-picker.webp) | ![반품 신청](docs/readme/buyer/claims-return-form.webp) | ![교환 신청](docs/readme/buyer/claims-exchange-form.webp) | ![신청 철회](docs/readme/buyer/claims-claim-withdraw-dialog.webp) |

| 반품 회수 | 환불 완료 | 교환 재배송 | 환불 실패 |
|---|---|---|---|
| ![반품 회수](docs/readme/buyer/claims-claim-return-collecting.webp) | ![환불 완료](docs/readme/buyer/claims-claim-return-refunded.webp) | ![교환 재배송](docs/readme/buyer/claims-claim-exchange-reshipped.webp) | ![환불 실패](docs/readme/buyer/claims-claim-refund-failed.webp) |

</details>

### 리뷰와 문의

구매확정 상품을 작성 기한과 함께 보여 줍니다. 리뷰에 사진을 붙이고 판매자 답글을 확인할 수 있습니다. 상품에 관한 질문은 해당 셀러에게, 서비스 이용 문의는 운영자에게 전달됩니다.

<details>
<summary>리뷰와 문의 화면 8장 보기</summary>

| 작성 가능한 리뷰 | 사진 리뷰 작성 | 내가 쓴 리뷰 | 판매자 답글 |
|---|---|---|---|
| ![작성 가능한 리뷰](docs/readme/buyer/reviews-my-reviews-pending.webp) | ![사진 리뷰 작성](docs/readme/buyer/reviews-review-write-ready.webp) | ![내가 쓴 리뷰](docs/readme/buyer/reviews-my-reviews-written.webp) | ![판매자 답글](docs/readme/buyer/reviews-product-reviews-seller-reply.webp) |

| 사진 리뷰 필터 | 문의 작성 | 답변 확인 | 서비스 문의 |
|---|---|---|---|
| ![사진 리뷰 필터](docs/readme/buyer/reviews-product-reviews-photo-only.webp) | ![문의 작성](docs/readme/buyer/inquiries-product-inquiry-write-filled.webp) | ![답변 확인](docs/readme/buyer/inquiries-my-product-inquiries-answered.webp) | ![서비스 문의](docs/readme/buyer/inquiries-service-inquiry-filled.webp) |

</details>

### 반려동물 SNS

팔로우한 계정의 글을 읽고 탐색·인기 탭에서 새 계정을 찾습니다. 사진이나 영상을 올리고 해시태그로 다른 글을 탐색합니다. 뮤트는 내 피드에서 숨기고, 차단은 서로의 게시물 접근과 팔로우 관계에 영향을 줍니다.

<details>
<summary>반려동물 SNS 화면 20장 보기</summary>

| 팔로잉 피드 | 탐색 | 인기 | 게시물 상세 |
|---|---|---|---|
| ![팔로잉 피드](docs/readme/buyer-sns-feed.webp) | ![탐색](docs/readme/buyer/sns-feed-feed-explore.webp) | ![인기](docs/readme/buyer/sns-feed-feed-popular.webp) | ![게시물 상세](docs/readme/buyer/sns-post-post-detail.webp) |

| 사진 게시물 작성 | 동영상 첨부 | 해시태그 선택 | 본문 수정 |
|---|---|---|---|
| ![사진 게시물 작성](docs/readme/buyer/sns-compose-compose-ready.webp) | ![동영상 첨부](docs/readme/buyer/sns-compose-compose-video.webp) | ![해시태그 선택](docs/readme/buyer/sns-compose-hashtag-picker-results.webp) | ![본문 수정](docs/readme/buyer/sns-compose-edit.webp) |

| 댓글 | 답글 | 글 좋아요 목록 | 댓글 좋아요 목록 |
|---|---|---|---|
| ![댓글](docs/readme/buyer/sns-post-comments.webp) | ![답글](docs/readme/buyer/sns-post-comment-reply-mode.webp) | ![글 좋아요 목록](docs/readme/buyer/sns-post-post-likers.webp) | ![댓글 좋아요 목록](docs/readme/buyer/sns-post-comment-likers.webp) |

| 내 프로필 | 저장한 글 | 다른 보호자 | 팔로워 |
|---|---|---|---|
| ![내 프로필](docs/readme/buyer/sns-profile-me.webp) | ![저장한 글](docs/readme/buyer/sns-profile-me-saved.webp) | ![다른 보호자](docs/readme/buyer/sns-profile-user-following.webp) | ![팔로워](docs/readme/buyer/sns-profile-followers.webp) |

| 계정 검색 | 해시태그 피드 | 게시물 신고 | 댓글 신고 |
|---|---|---|---|
| ![계정 검색](docs/readme/buyer/sns-search-hashtag-results-sns-users.webp) | ![해시태그 피드](docs/readme/buyer/sns-search-hashtag-hashtag.webp) | ![게시물 신고](docs/readme/buyer/sns-feed-feed-report-sheet.webp) | ![댓글 신고](docs/readme/buyer/sns-post-comment-report-sheet.webp) |

</details>

### 내 정보와 설정

대표 반려동물의 정보는 상품 상세의 유사 체중 리뷰 요약에도 쓰입니다. 계정에서는 배송지, 차단·뮤트 목록, 이용 약관과 공지를 확인합니다.

<details>
<summary>내 정보와 설정 화면 20장 보기</summary>

| 마이페이지 | 프로필 수정 | 휴대폰 인증 | 탈퇴 제한 |
|---|---|---|---|
| ![마이페이지](docs/readme/buyer/mypage-mypage.webp) | ![프로필 수정](docs/readme/buyer/mypage-profile-edit.webp) | ![휴대폰 인증](docs/readme/buyer/mypage-verify-code-sent.webp) | ![탈퇴 제한](docs/readme/buyer/mypage-withdraw-blocked.webp) |

| 반려동물 목록 | 반려동물 추가 | 배송지 목록 | 배송지 수정 |
|---|---|---|---|
| ![반려동물 목록](docs/readme/buyer/pets-pets.webp) | ![반려동물 추가](docs/readme/buyer/pets-pet-new-ready.webp) | ![배송지 목록](docs/readme/buyer/addresses-addresses.webp) | ![배송지 수정](docs/readme/buyer/addresses-address-edit.webp) |

| 차단 목록 | 뮤트 목록 | 설정 | 이용 약관 |
|---|---|---|---|
| ![차단 목록](docs/readme/buyer/mypage-sns-relations-blocks.webp) | ![뮤트 목록](docs/readme/buyer/mypage-sns-relations-mutes.webp) | ![설정](docs/readme/buyer/settings-settings.webp) | ![이용 약관](docs/readme/buyer/settings-consents.webp) |

| 공지 목록 | 공지 상세 | 자주 묻는 질문 | 이용 가이드 |
|---|---|---|---|
| ![공지 목록](docs/readme/buyer/settings-notices.webp) | ![공지 상세](docs/readme/buyer/settings-notice-detail-pinned.webp) | ![자주 묻는 질문](docs/readme/buyer/settings-faq-search.webp) | ![이용 가이드](docs/readme/buyer/settings-guidelines.webp) |

| 개인정보 안내 | 데이터 삭제 | 알림 설정 | 채팅 준비 화면 |
|---|---|---|---|
| ![개인정보 안내](docs/readme/buyer/settings-privacy.webp) | ![데이터 삭제](docs/readme/buyer/settings-data-deletion.webp) | ![알림 설정](docs/readme/buyer/settings-notifications.webp) | ![채팅 준비 화면](docs/readme/buyer/chat-chat-coming-soon.webp) |

</details>


## 셀러센터

### 입점과 스토어 운영

판매자 유형별로 필요한 서류를 받고 신청서를 임시저장합니다. 제출 뒤에는 심사 상태와 반려 사유를 확인합니다. 승인된 셀러는 스토어와 공통 배송 정책을 관리합니다.

<details>
<summary>입점과 스토어 운영 화면 8장 보기</summary>

| 판매자 로그인 | 입점 신청 |
|---|---|
| ![판매자 로그인](docs/readme/seller/login-apply-login.webp) | ![입점 신청](docs/readme/seller/login-apply-application.webp) |

| 증빙 서류 | 반려 사유 |
|---|---|
| ![증빙 서류](docs/readme/seller/login-apply-documents.webp) | ![반려 사유](docs/readme/seller/login-apply-rejected.webp) |

| 업무 대시보드 | 스토어 설정 |
|---|---|
| ![업무 대시보드](docs/readme/seller-dashboard.webp) | ![스토어 설정](docs/readme/seller/store-profile.webp) |

| 기본 배송비와 무료배송 기준 | 반품지 |
|---|---|
| ![기본 배송비와 무료배송 기준](docs/readme/seller/shipping-policy-policy.webp) | ![반품지](docs/readme/seller/shipping-policy-return-address.webp) |

</details>

### 상품 등록과 검수

상품명으로 초안을 받아 비어 있는 항목을 채웁니다. 판매자가 가격·할인과 옵션별 재고를 정한 뒤 상품을 등록합니다. 검수에 걸린 상품은 근거를 읽고 문구를 수정하거나 이의를 제기할 수 있습니다.

<details>
<summary>상품 등록과 검수 화면 10장 보기</summary>

| 상품 목록 | 임시저장 목록 |
|---|---|
| ![상품 목록](docs/readme/seller-products.webp) | ![임시저장 목록](docs/readme/seller/products-drafts-drawer.webp) |

| AI 초안 | 이미지와 상세 설명 |
|---|---|
| ![AI 초안](docs/readme/seller/products-product-new-ai-draft.webp) | ![이미지와 상세 설명](docs/readme/seller/products-product-new-images-description.webp) |

| 옵션 구성 | 상품 수정 |
|---|---|
| ![옵션 구성](docs/readme/seller/products-product-new-options.webp) | ![상품 수정](docs/readme/seller/products-product-edit.webp) |

| 옵션별 재고 조정 | 검수 상태별 조회 |
|---|---|
| ![옵션별 재고 조정](docs/readme/seller/products-stock-drawer-options.webp) | ![검수 상태별 조회](docs/readme/seller/products-products-inspection-rejected.webp) |

| 위반 문구와 수정 안내 | 이의 제기 |
|---|---|
| ![위반 문구와 수정 안내](docs/readme/seller/products-inspection-rejected-1.webp) | ![이의 제기](docs/readme/seller/products-inspection-appeal-typed.webp) |

</details>

### 발주와 배송

신규 주문을 접수하고 운송장을 등록합니다. 취소·반품·교환은 처리 단계별로 모아 봅니다. 교환 건은 회수를 마친 뒤 재배송 송장을 별도로 등록합니다.

<details>
<summary>발주와 배송 화면 10장 보기</summary>

| 주문과 배송 목록 | 결제 완료 주문 |
|---|---|
| ![주문과 배송 목록](docs/readme/seller/orders-orders.webp) | ![결제 완료 주문](docs/readme/seller/orders-order-detail-paid.webp) |

| 택배사와 송장 입력 | 배송 중 주문 |
|---|---|
| ![택배사와 송장 입력](docs/readme/seller/orders-shipment-dialog-filled.webp) | ![배송 중 주문](docs/readme/seller/orders-order-detail-shipping.webp) |

| 클레임 목록 | 교환 요청 상세 |
|---|---|
| ![클레임 목록](docs/readme/seller/claims-claims.webp) | ![교환 요청 상세](docs/readme/seller/claims-claim-detail-exchange-req.webp) |

| 귀책 사유 선택 | 회수 진행 |
|---|---|
| ![귀책 사유 선택](docs/readme/seller/claims-approve-return-dialog-selected.webp) | ![회수 진행](docs/readme/seller/claims-claim-detail-collecting.webp) |

| 재배송 대기 | 환불 실패 상세 |
|---|---|
| ![재배송 대기](docs/readme/seller/claims-claim-detail-reship-pending.webp) | ![환불 실패 상세](docs/readme/seller/claims-claim-detail-refund-failed.webp) |

</details>

### 고객 응대와 정산

상품 문의와 리뷰 답글을 별도로 처리합니다. 정산 화면에서는 기간을 바꿔 매출과 정산 내역을 확인하고 주문별 금액을 살펴봅니다.

<details>
<summary>고객 응대와 정산 화면 8장 보기</summary>

| 고객 문의 | 비밀 문의 |
|---|---|
| ![고객 문의](docs/readme/seller/inquiries-inquiries.webp) | ![비밀 문의](docs/readme/seller/inquiries-inquiry-detail-secret.webp) |

| 리뷰 목록 | 리뷰 답글 작성 |
|---|---|
| ![리뷰 목록](docs/readme/seller/reviews-reviews.webp) | ![리뷰 답글 작성](docs/readme/seller/reviews-review-reply-editor.webp) |

| 매출과 정산 | 정산 상세 |
|---|---|
| ![매출과 정산](docs/readme/seller/settlements-settlements.webp) | ![정산 상세](docs/readme/seller/settlements-detail.webp) |

| 공지 목록 | 공지 상세 |
|---|---|
| ![공지 목록](docs/readme/seller/notices-notices.webp) | ![공지 상세](docs/readme/seller/notices-detail.webp) |

</details>


## 관리자 웹

### 입점 심사와 계정

대시보드에서 처리할 일로 이동합니다. 제출 서류를 확인해 입점을 승인하거나 사유를 남겨 반려합니다. 회원 제재와 셀러 판매 정지는 적용 대상과 해제 이력이 다릅니다.

<details>
<summary>입점 심사와 계정 화면 8장 보기</summary>

| 관리자 로그인 | 운영 대시보드 |
|---|---|
| ![관리자 로그인](docs/readme/admin/login-login.webp) | ![운영 대시보드](docs/readme/admin/dashboard-dashboard.webp) |

| 입점 심사 목록 | 반려 사유 선택 |
|---|---|
| ![입점 심사 목록](docs/readme/admin/seller-applications-applications.webp) | ![반려 사유 선택](docs/readme/admin/seller-applications-application-reject-preset.webp) |

| 셀러 목록 | 판매 정지 사유 |
|---|---|
| ![셀러 목록](docs/readme/admin/sellers-sellers.webp) | ![판매 정지 사유](docs/readme/admin/sellers-seller-suspend-form-other.webp) |

| 회원 목록 | 이용 제한 |
|---|---|
| ![회원 목록](docs/readme/admin/members-members.webp) | ![이용 제한](docs/readme/admin/members-member-restrict-form.webp) |

</details>

### 검수와 상품 관리

검수 큐에서는 운영자의 판단이 필요한 상품을 처리합니다. 모니터링에서는 통과를 포함한 개별 검수 진행 상황을, 지표에서는 기간별 처리량과 지연·비용을 봅니다. 카탈로그는 검수 이력과 무관하게 모든 상품을 조회합니다.

<details>
<summary>검수와 상품 관리 화면 10장 보기</summary>

| 검수 대기 목록 | 이의 제기와 근거 |
|---|---|
| ![검수 대기 목록](docs/readme/admin/ai-queue-queue-list.webp) | ![이의 제기와 근거](docs/readme/admin-ai-queue.webp) |

| 반려 사유 입력 | 수정으로 종료된 건 |
|---|---|
| ![반려 사유 입력](docs/readme/admin/ai-queue-queue-reject-reason.webp) | ![수정으로 종료된 건](docs/readme/admin/ai-queue-queue-filter-superseded.webp) |

| 검수 모니터링 | 판정 상세 |
|---|---|
| ![검수 모니터링](docs/readme/admin/ai-monitoring-monitor-list.webp) | ![판정 상세](docs/readme/admin/ai-monitoring-monitor-detail-flag.webp) |

| 검수 지표 | 지연과 판정 분포 |
|---|---|
| ![검수 지표](docs/readme/admin/ai-metrics-metrics-top.webp) | ![지연과 판정 분포](docs/readme/admin/ai-metrics-metrics-latency-judgment.webp) |

| 상품 카탈로그 | 판매 중지 |
|---|---|
| ![상품 카탈로그](docs/readme/admin/product-catalog-catalog.webp) | ![판매 중지](docs/readme/admin/product-catalog-product-suspend-form.webp) |

</details>

### 주문과 분쟁

주문 목록에서는 발송 지연 건을 골라 배송 상황을 확인합니다. 클레임에서는 구매자 요청과 셀러 처리 이력을 함께 보고 운영자의 개입 사유와 귀책을 남깁니다.

<details>
<summary>주문과 분쟁 화면 6장 보기</summary>

| 주문 배송 모니터링 | 지연 주문 상세 |
|---|---|
| ![주문 배송 모니터링](docs/readme/admin-orders-monitoring.webp) | ![지연 주문 상세](docs/readme/admin/orders-monitoring-order-detail-delayed.webp) |

| 진행 중인 클레임 | 운영자 개입 |
|---|---|
| ![진행 중인 클레임](docs/readme/admin/claims-claims-list-open.webp) | ![운영자 개입](docs/readme/admin/claims-claim-intervention-form.webp) |

| 환불 실패 클레임 | 해당 주문의 환불 상태 |
|---|---|
| ![환불 실패 클레임](docs/readme/admin/claims-claim-detail-refund-failed.webp) | ![해당 주문의 환불 상태](docs/readme/admin/orders-monitoring-order-detail-refund-failed.webp) |

</details>

### 신고와 운영 기록

신고 대상에 따라 게시물·댓글이나 계정에 조치합니다. 리뷰의 블라인드와 해제, 서비스 문의 답변, 공지 게시와 관리 권한 변경을 각 메뉴에서 처리하고 액션 로그에서 결과를 조회합니다.

<details>
<summary>신고와 운영 기록 화면 10장 보기</summary>

| 신고 목록 | 게시물 신고 상세 |
|---|---|
| ![신고 목록](docs/readme/admin/reports-reports-list.webp) | ![게시물 신고 상세](docs/readme/admin/reports-report-detail-sns-post.webp) |

| 리뷰 관리 | 블라인드 사유 |
|---|---|
| ![리뷰 관리](docs/readme/admin/reviews-reviews-list.webp) | ![블라인드 사유](docs/readme/admin/reviews-review-blind-form.webp) |

| 서비스 문의 | 답변 작성 |
|---|---|
| ![서비스 문의](docs/readme/admin/inquiries-inquiries-list.webp) | ![답변 작성](docs/readme/admin/inquiries-inquiry-answer-form.webp) |

| 공지 관리 | 공지 작성 |
|---|---|
| ![공지 관리](docs/readme/admin/notices-notices.webp) | ![공지 작성](docs/readme/admin/notices-notice-new-filled.webp) |

| 관리자 권한 | 액션 로그 |
|---|---|
| ![관리자 권한](docs/readme/admin/admins-admins.webp) | ![액션 로그](docs/readme/admin/audit-log-audit-log.webp) |

</details>

## 설계와 구현

세 웹은 React 19와 TypeScript로 작성하고 Vite로 빌드합니다. TanStack Router로 경로와 검색 조건을 관리하고, TanStack Query로 서버 응답을 캐시합니다. Tailwind CSS 설정과 공통 컴포넌트는 패키지로 공유합니다. pnpm 워크스페이스와 Turborepo로 앱과 패키지의 빌드 순서를 관리합니다.

```text
apps/
├── web-buyer/           쇼핑, 결제, 리뷰, SNS를 제공하는 모바일 웹
├── web-seller/          입점부터 정산까지 판매자 업무
├── web-admin/           심사, 검수, 분쟁 처리와 운영 기록
└── mobile/              Expo·React Native 앱의 기본 구조
packages/
├── api/                 OpenAPI 명세, Orval 생성 코드, 공통 axios 클라이언트
├── design-system/       디자인 토큰과 웹·네이티브 UI
├── domain/              UI에 의존하지 않는 타입과 로직
└── config/              TypeScript, ESLint, Tailwind 공용 설정
```

각 앱에서 `routes/`는 URL과 페이지를 연결하고 `features/`는 업무별 화면과 서버 요청을 묶습니다. 여러 기능에서 쓰는 주문 시도 정보나 배송지 조회는 `shared/`에 둡니다. ESLint로 다른 기능 폴더의 구현을 직접 가져오는 의존을 검사합니다.

### 세 API에서 로그인 상태를 공유하는 방법

셀러가 상품 등록 화면을 열면 로그인·카테고리·파일 업로드 URL 발급은 구매자 API가, 상품 저장은 셀러 API가 처리합니다. [공통 클라이언트](packages/api/src/client.ts)는 요청 경로에 따라 호스트를 바꿉니다. 한 앱에서 여러 요청이 동시에 401을 받아도 진행 중인 토큰 갱신 요청을 공유하고 개별 요청의 재시도는 한 번으로 제한합니다.

### 결제창을 닫은 뒤 같은 주문으로 돌아가기

[주문서](apps/web-buyer/src/features/checkout/components/CheckoutScreen.tsx)는 요청 내용이 같으면 같은 `Idempotency-Key`를 보냅니다. 주문 생성 뒤 결제창을 닫아도 만료 전에는 저장해 둔 금액과 수단으로 결제를 이어갑니다. 장바구니가 그사이 달라졌다면 새 주문을 시작할 수 있습니다. [결제 결과 화면](apps/web-buyer/src/features/payment/components/PaymentResultScreen.tsx)은 다시 열 때도 서버에 결제 확정 여부를 묻습니다.

### 검수 대기열과 모니터링을 분리한 이유

운영자가 승인할 상품은 검수 큐에, 아직 처리 중이거나 이미 통과한 요청은 모니터링에 표시합니다. [모니터링 쿼리](apps/web-admin/src/features/inspection-monitor/inspection-monitor.queries.ts)는 진행 중인 건이 있을 때 3초, 없을 때 30초마다 갱신합니다. 백그라운드 탭에서는 주기 조회를 멈추고 다음 응답이 오는 동안 직전 표를 유지합니다.

### 구현 범위

- 구매자 채팅은 준비 화면입니다. 구매자 알림 설정은 화면 안에서만 바뀌고, 셀러 알림 수신 설정도 서버에 저장되지 않습니다. 게시된 공지는 API로 조회합니다.
- 구매자의 동의 관리 화면은 [활성 약관 조회](apps/web-buyer/src/features/settings/settings.queries.ts)까지 지원합니다. 탈퇴 제한과 계정 삭제 안내는 별도 화면입니다.
- 구매자 화면은 `web-buyer`에서 확인합니다. Expo 앱은 기본 구조만 포함합니다. 정산 화면의 지급 예정액은 실제 계좌 이체 결과와 구분합니다.

## 로컬 실행

Node.js 22와 pnpm 11.9.0을 기준으로 합니다. 로그인과 거래를 확인하려면 [백엔드 실행 안내](https://github.com/SOMEHOW-VVORKING/aechak_be#로컬에서-띄우기)를 참고해 API도 준비합니다.

```bash
pnpm install --frozen-lockfile

# 각 앱을 별도 터미널에서 실행
pnpm --filter @aechak/web-buyer dev   # http://localhost:5175
pnpm --filter @aechak/web-seller dev  # http://localhost:5173
pnpm --filter @aechak/web-admin dev   # http://localhost:5174
```

| 빌드 변수 | 대상 | 개발 기본 주소 |
|---|---|---|
| `VITE_API_BASE_URL` | 세 앱의 인증과 공통 API | `http://localhost:8080` |
| `VITE_SELLER_API_BASE_URL` | 셀러센터 | `http://localhost:8081` |
| `VITE_ADMIN_API_BASE_URL` | 관리자 웹 | `http://localhost:8082` |
| `VITE_MEDIA_BASE_URL` | 상품 이미지 등 미디어 | 사용하는 저장소의 공개 URL |

배포용 번들은 시작할 때 [API 주소를 검사](packages/api/src/env.ts)합니다. 각 앱의 필수 주소가 비었거나 localhost이면 설정 오류를 표시합니다. Cloudflare Pages에 올릴 때는 [앱별 설정표](docs/deploy-env.md)를 참고하세요.

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm openapi:generate:check
pnpm --filter @aechak/web-buyer test:e2e
pnpm --filter @aechak/web-seller test:e2e
pnpm --filter @aechak/web-admin test:e2e
```

[구매자 웹 구현 기록](docs/web-buyer-notes.md) · [셀러센터와 관리자 웹 구현 기록](docs/web-seller-admin-notes.md) · [디자인 시스템](docs/design-system/) · [저장소 규칙](AGENTS.md)
