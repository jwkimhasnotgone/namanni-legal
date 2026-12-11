---
layout: default
---

<style>
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans KR", sans-serif; }
  .policy-header { text-align: center; padding: 2rem 0 1.5rem; border-bottom: 2px solid #2DB4A8; margin-bottom: 2rem; }
  .policy-header h1 { font-size: 1.8rem; color: #155f5b; margin-bottom: 0.4rem; }
  .policy-header .date { color: #6b7280; font-size: 0.95rem; }
  .section { margin-bottom: 2rem; }
  .section h2 { font-size: 1.1rem; font-weight: 700; color: #155f5b; border-left: 4px solid #2DB4A8; padding-left: 0.75rem; margin-bottom: 1rem; }
  table { width: 100%; border-collapse: collapse; margin: 0.75rem 0; font-size: 0.92rem; }
  th { background: #e6f7f6; color: #155f5b; font-weight: 600; padding: 0.6rem 0.8rem; border: 1px solid #b2e0dd; text-align: left; }
  td { padding: 0.6rem 0.8rem; border: 1px solid #d1d5db; vertical-align: top; }
  tr:nth-child(even) td { background: #f9fefe; }
  .badge { display: inline-block; padding: 0.2rem 0.5rem; border-radius: 4px; font-size: 0.8rem; font-weight: 600; }
  .badge-required { background: #fef2f2; color: #b91c1c; }
  .badge-optional { background: #f0fdf4; color: #166534; }
  ul { padding-left: 1.4rem; }
  li { margin-bottom: 0.4rem; line-height: 1.6; }
  .contact-box { background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 8px; padding: 1rem 1.2rem; margin-top: 0.5rem; }
  .contact-box p { margin: 0.2rem 0; font-size: 0.95rem; }
  .note { color: #6b7280; font-size: 0.88rem; margin-top: 0.4rem; }
</style>

<div class="policy-header">
  <h1>개인정보 처리방침</h1>
  <p>남았니 (Namanni)</p>
  <p class="date">시행일: 2026년 12월 12일 · 최종 개정: 2026년 12월 12일</p>
  <p class="note">이번 개정은 9절의 7일 전 고지 없이 게시일(2026년 12월 12일)부터 바로 시행합니다. 이전 방침: <a href="https://github.com/jwkimhasnotgone/namanni-legal/blob/88f2762/index.md">2026년 7월 25일 개정본</a>(지금까지 적용) · <a href="https://github.com/jwkimhasnotgone/namanni-legal/blob/5852959/index.md">2026년 12월 21일 시행 예정이던 개정본</a>(이번 개정에 포함되어 함께 시행). 주요 변경: 로그인 복원 키 항목 추가, 같이 쓰기(목록 공유) 항목과 공개 범위 추가, 국외 이전 업체 추가(Anthropic·GitHub), 백업 보관 기간 명시, 접속 기록 항목 명시.</p>
</div>

<div class="section">
<h2>1. 수집하는 개인정보</h2>
<table>
  <thead>
    <tr><th>항목</th><th>필수 여부</th><th>수집 목적</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>기기 식별자 (FCM 토큰, 앱이 생성한 기기 UUID)</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>푸시 알림 발송, 기기 중복 로그인 방지</td>
    </tr>
    <tr>
      <td>등록한 생필품 이름 (직접 입력)</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>재고 관리, 알림 내용 구성</td>
    </tr>
    <tr>
      <td>사용자 식별자 (UUID)</td>
      <td><span class="badge badge-required">필수</span> <span class="note">자동 생성</span></td>
      <td>서비스 이용, 데이터 저장</td>
    </tr>
    <tr>
      <td>이메일 주소</td>
      <td><span class="badge badge-optional">선택</span></td>
      <td>계정 복원, 로그인</td>
    </tr>
    <tr>
      <td>로그인 복원 키 (공개키, 키 ID, 생성·마지막 사용 시각) <span class="note">Android에서 이메일 계정을 연결하면 자동 생성</span></td>
      <td><span class="badge badge-optional">선택</span> <span class="note">이메일 연결 시</span></td>
      <td>새 Android 기기로 옮겼을 때 로그인 상태 자동 복원</td>
    </tr>
    <tr>
      <td>같이 쓰기 관계 (목록 소유자·참여자의 사용자 식별자, 참여 시각)와 초대 기록 (초대 링크의 해시값, 만료·사용 시각, 사용한 사람의 식별자)</td>
      <td><span class="badge badge-optional">선택</span> <span class="note">같이 쓰기를 켤 때</span></td>
      <td>초대한 사람의 목록을 함께 보고 답하기</td>
    </tr>
    <tr>
      <td>같이 쓰는 목록의 응답자 (응답마다 답한 참여자의 사용자 식별자)</td>
      <td><span class="badge badge-optional">선택</span> <span class="note">같이 쓰기를 켤 때</span></td>
      <td>누가 답했는지 구분, 목록 소유자의 데이터 내보내기</td>
    </tr>
    <tr>
      <td>앱 사용 데이터 (응답 패턴, 화면 이용 기록)</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>소진 시점 예측, 서비스 개인화</td>
    </tr>
    <tr>
      <td>알림 설정 (알림 시간대, 방해금지 시간)</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>알림 발송 시각 결정</td>
    </tr>
    <tr>
      <td>기기·앱 정보 (제조사, OS 버전, 앱 버전)</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>알림 도달 진단, 오류 대응</td>
    </tr>
    <tr>
      <td>접속 기록 (IP 주소, 접속 일시, 기기·브라우저 정보)</td>
      <td><span class="badge badge-required">필수</span> <span class="note">자동 생성</span></td>
      <td>로그인 유지, 비정상 이용(자동화된 접속) 판별</td>
    </tr>
    <tr>
      <td>오류 및 진단 기록</td>
      <td><span class="badge badge-required">필수</span></td>
      <td>장애 대응, 서비스 품질 개선</td>
    </tr>
  </tbody>
</table>
<p class="note">로그인 복원 키의 비밀키와 사용자 식별자(UUID)는 서버가 아니라 기기의 Google Play 서비스에 보관되며, 새 기기로는 기기의 화면 잠금으로 종단 간 암호화된 백업 또는 기기 간 직접 전송으로만 옮겨집니다(Google도 내용을 볼 수 없습니다). 서버에는 공개키와 키 ID만 저장합니다.</p>
</div>

<div class="section">
<h2>2. 보유 및 이용 기간</h2>
<ul>
  <li><strong>회원:</strong> 탈퇴 시까지 보유 후 즉시 파기 (백업본은 아래 '백업' 참조)</li>
  <li><strong>비회원 (게스트):</strong> 앱 삭제 시 로컬 접근 불가. 마지막 이용일로부터 180일 후 서버 데이터 자동 삭제. 같이 쓰는 목록은 참여자가 그 목록을 이용한 것도 마지막 이용으로 봅니다.</li>
  <li><strong>로그인 복원 키:</strong> 회원 탈퇴 시까지 보유. 로그아웃할 때도 지우려고 시도하지만, 앱 삭제·기기 교체 등으로 남은 키는 탈퇴 시 함께 삭제됩니다.</li>
  <li><strong>같이 쓰기:</strong> 목록 소유자가 탈퇴하면 그 목록과 응답이 모두 삭제되어 참여자도 더 볼 수 없습니다. 참여자가 탈퇴하면 참여 기록은 삭제되고, 그 사람이 남긴 응답은 목록의 학습 이력으로 남되 응답자 식별자는 지워집니다.</li>
  <li><strong>활동 로그:</strong> 30일 보관 후 자동 삭제</li>
  <li><strong>백업:</strong> 장애 복구를 위해 서버 데이터베이스 전체를 하루 1회 암호화해 백업하며, 백업본은 최대 14일 보관 후 순환 삭제됩니다. 탈퇴·삭제된 데이터도 백업본에는 최대 14일 남은 뒤 삭제되며, 그동안 장애 복구 외의 목적으로 이용하지 않습니다.</li>
</ul>
</div>

<div class="section">
<h2>3. 개인정보의 파기 절차 및 방법</h2>
<ul>
  <li><strong>파기 절차:</strong> 보유 기간 만료 또는 처리 목적 달성 후 내부 방침에 따라 지체 없이 파기합니다.</li>
  <li><strong>파기 방법:</strong> 전자적 파일은 복구할 수 없는 방법으로 영구 삭제하며, 종이 문서는 분쇄 또는 소각합니다.</li>
</ul>
</div>

<div class="section">
<h2>4. 제3자 제공</h2>
<p>제3자에게 개인정보를 제공하지 않습니다.</p>
<p class="note">같이 쓰기를 켜면, 직접 초대해 참여한 사람에게 같은 목록의 생필품 이름과 남은 정도·응답 기록이 보입니다. 이메일·알림 설정 등 그 밖의 정보는 서로 보이지 않습니다.</p>
</div>

<div class="section">
<h2>5. 개인정보의 국외 이전</h2>
<p>서비스 제공을 위해 아래 업체에 개인정보 처리를 위탁하고 있습니다.</p>
<table>
  <thead>
    <tr><th>수탁 업체</th><th>위탁 업무</th><th>이전 항목</th><th>보유 기간</th><th>소재지</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Supabase Inc.</td>
      <td>데이터베이스 호스팅</td>
      <td>UUID, 이메일, 생필품 이름, 응답 데이터, 같이 쓰기 관계·초대 기록, 로그인 복원 키(공개키), 기기 식별자, 기기·앱 정보, 접속 기록, 진단 기록</td>
      <td>회원 탈퇴 또는 데이터 삭제 시까지</td>
      <td>미국</td>
    </tr>
    <tr>
      <td>Google LLC (Firebase)</td>
      <td>푸시 알림 전송</td>
      <td>FCM 토큰, 알림 내용(등록한 생필품 이름 포함), 알림 응답용 인증 토큰</td>
      <td>토큰 갱신 또는 삭제 시까지</td>
      <td>미국</td>
    </tr>
    <tr>
      <td>Functional Software, Inc. (Sentry)</td>
      <td>앱 오류 및 성능 진단</td>
      <td>오류 내용(스택 트레이스), 앱 버전, 기기 모델, OS 버전</td>
      <td>Sentry 보존 정책에 따름</td>
      <td>미국</td>
    </tr>
    <tr>
      <td>Apple Inc. (APNs)</td>
      <td>푸시 알림 전달 (iOS 기기)</td>
      <td>기기 푸시 토큰, 알림 내용(등록한 생필품 이름 포함)</td>
      <td>전달 완료 시까지</td>
      <td>미국</td>
    </tr>
    <tr>
      <td>Anthropic, PBC</td>
      <td>운영 분석 보조 (AI 도구를 이용한 서비스 운영·통계 분석, 문의 응대 지원)</td>
      <td>사용자 식별자(UUID), 응답·사용 기록(등록한 생필품 이름 포함), 접속 기록, 문의 내용(보낸 이메일 주소 포함)</td>
      <td>Anthropic 보존 정책에 따름</td>
      <td>미국</td>
    </tr>
    <tr>
      <td>GitHub, Inc.</td>
      <td>암호화된 백업 보관</td>
      <td>서버 데이터베이스 전체 (암호화된 상태로만 보관되며, GitHub은 내용을 열람할 수 없습니다)</td>
      <td>최대 14일</td>
      <td>미국</td>
    </tr>
  </tbody>
</table>
<p class="note">오류 진단 시 앱이 계정 식별자(UUID)나 이메일을 함께 전송하지는 않습니다. 다만 Sentry는 오류 집계를 위해 자체 설치 식별자를 부여하며, 오류 메시지 본문에 관련 정보가 포함될 수 있습니다.</p>
<p class="note">운영 분석에는 집계 통계를 우선 이용하며, 계정 단위 기록은 비정상 이용 판별·장애 대응·문의 응대에 필요한 경우에만 다룹니다.</p>
<p class="note">정보주체는 국외 이전에 대해 동의를 거부할 수 있으며, 거부 시 푸시 알림 및 클라우드 동기화 기능을 이용할 수 없습니다.</p>
</div>

<div class="section">
<h2>6. 정보주체의 권리 및 행사 방법</h2>
<ul>
  <li>앱 설정 → <strong>"내 데이터 내보내기"</strong>로 수집된 데이터를 JSON 형식으로 다운로드할 수 있습니다.</li>
  <li>앱 설정 → <strong>"데이터 삭제"</strong> 또는 <strong>"회원 탈퇴"</strong>로 계정과 저장된 데이터(등록한 생필품, 응답 기록, 알림 설정, 계정 정보)를 즉시 삭제할 수 있습니다.</li>
  <li>문의: <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a></li>
</ul>
<p class="note">푸시 발송 사업자(Google·Apple)가 보유하는 기기 토큰과 오류 진단 사업자(Sentry)의 오류 기록은 각 사업자의 보존 정책에 따라 별도로 만료·삭제됩니다. 암호화 백업본에 남은 데이터는 2절에 따라 최대 14일 뒤 삭제됩니다.</p>
</div>

<div class="section">
<h2>7. 계정 및 데이터 삭제 요청</h2>
<p>앱을 설치하지 않은 상태에서도 아래 방법으로 삭제를 요청할 수 있습니다.</p>
<ul>
  <li><strong>앱에서 직접 삭제:</strong> 앱 설정 → "데이터 삭제" 또는 "회원 탈퇴" (즉시 처리)</li>
  <li><strong>이메일로 요청:</strong> <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a>으로 가입 시 사용한 이메일 주소를 알려주시면 본인 확인 후 처리합니다.</li>
</ul>
<p class="note">삭제되는 데이터: 계정 정보(이메일·식별자), 등록한 생필품, 응답 기록, 알림 설정, 기기 식별자, 활동 로그, 그리고 회원 탈퇴 시 로그인 복원 키·같이 쓰기 관계·초대 기록. 처리 기간: 요청 접수 후 30일 이내(앱 내 삭제는 즉시). 암호화 백업본에서는 삭제 후 최대 14일 뒤 함께 삭제됩니다.</p>
</div>

<div class="section">
<h2>8. 개인정보 보호 책임자</h2>
<div class="contact-box">
  <p><strong>이름:</strong> 김재웅</p>
  <p><strong>이메일:</strong> <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a></p>
</div>
</div>

<div class="section">
<h2>9. 개인정보 처리방침 변경</h2>
<p>이 방침은 시행일로부터 적용됩니다. 법령이나 서비스 변경에 따라 내용이 수정될 경우, 변경 사항을 앱 내 공지를 통해 시행 7일 전에 고지합니다.</p>
</div>
