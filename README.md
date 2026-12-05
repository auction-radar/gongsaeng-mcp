# 공생 MCP (Gongsaeng MCP)

전세 계약 전에 그 집을 점검하도록 돕는 **원격 MCP 서버**입니다. 주소·동호·보증금으로 경매로 넘어갈 때 보증금 회수 가능성, HUG 전세보증 가심사, 위반건축물 표시, 공시가격, 동네 주택 경매 현황, 전세사기 피해예방 안내 글을 조회합니다.

설치할 것이 없습니다. 아래 주소 하나만 AI 앱에 등록하면 됩니다.

```
https://kgong.kr/mcp
```

- 방식: MCP Streamable HTTP (원격)
- 인증: 없음 · 무료
- 모든 도구는 **읽기 전용**입니다.
- 운영: 옥탑(Oktop) · 서비스 https://kgong.kr/

> 이 저장소에는 연결 안내만 있습니다. 서버 소스 코드는 공개하지 않습니다.

## English

A remote MCP server that helps tenants in Korea check a home before a jeonse (lump-sum deposit) lease: deposit-return risk if the home went to auction, a HUG deposit-guarantee pre-check, illegal-building marks, the official price, local housing auction statistics and a jeonse-fraud prevention guide. No installation, no sign-in, free and read-only.

---

## 연결 방법 / How to connect

### Gemini CLI
```bash
gemini extensions install https://github.com/auction-radar/gongsaeng-mcp
```

### Claude (claude.ai · Claude Desktop)
설정 → 커넥터 → 사용자 지정 커넥터 추가 → URL `https://kgong.kr/mcp` (Settings → Connectors → Add custom connector).

### Claude Code
```bash
claude mcp add --transport http gongsaeng https://kgong.kr/mcp
```

### 그 밖의 MCP 클라이언트 / Other MCP clients
```json
{
  "mcpServers": {
    "gongsaeng": { "type": "http", "url": "https://kgong.kr/mcp" }
  }
}
```

---

## 도구 / Tools

| 도구 | 하는 일 |
|---|---|
| `check_jeonse_risk` | 전세 위험 결론(돌려받을 수 있나) |
| `check_hug_guarantee` | HUG 전세보증 가심사 |
| `check_building_violation` | 위반건축물 표시 |
| `get_public_price` | 공시가격 |
| `get_area_auction_stats` | 동네 주택 경매 현황 |
| `get_jeonse_fraud_guide` | 전세사기 피해예방 가이드 |

## 범위와 한계 / Scope and limits

**전문 자문이 아닙니다.** 결과는 공개 자료로 계산한 참고 정보이며 법률·금융·부동산 자문이 아니고, 변호사·공인중개사·보증기관의 확인을 대신하지 않습니다. 위험 결론은 등기부를 보기 전의 계산이라 가정과 함께 보여 줍니다. HUG 결과는 가심사이며 승인 여부가 아닙니다.

**Not professional advice.** Results are reference information computed from public data. They are not legal, financial or real-estate advice and do not replace a lawyer, licensed broker or the guarantee institution's own review. The risk result is computed before reading the property register and is shown with its assumptions; the HUG result is a preview, not an approval.

### 자사 안내 / Own promotion
공생과 경매레이더(auction-radar.com, 유료 요금제 있음)는 같은 회사(옥탑)가 운영합니다. 전세사기 안내 글(get_jeonse_fraud_guide)에는 경매레이더와 공생 안내가 들어 있고, 모든 답에는 kgong.kr 공생 페이지 링크가 붙습니다. 제휴 링크나 외부 광고는 없습니다.

Gongsaeng and Auction Radar (auction-radar.com, which has paid plans) are run by the same company, Oktop. The guide articles (get_jeonse_fraud_guide) mention Auction Radar and Gongsaeng, and every answer links to the Gongsaeng page on kgong.kr. There are no affiliate links or third-party ads.

## 문서 / Documents

- 안내 / Docs: https://auction-radar.com/legal/gongsaeng_en.html
- 개인정보처리방침 / Privacy: https://auction-radar.com/legal/privacy_en.html
- 이용약관 / Terms: https://auction-radar.com/legal/terms_en.html
- 문의 / Support: auctioning@auction-radar.com
