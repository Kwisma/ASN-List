# ASN-List

实时更新的 ASN 和 IP 数据库。
country 目录ASN如下：

- ASN-HU Hungary
- ASN-IE Ireland
- ASN-NG Nigeria
- ASN-SI Slovenia
- ASN-GR Greece
- ASN-PA Panama
- ASN-MM Myanmar
- ASN-GE Georgia
- ASN-KH Cambodia
- ASN-LI Liechtenstein
- ASN-SS South Sudan
- ASN-IM Isle of Man
- ASN-SL Sierra Leone
- ASN-QA Qatar
- ASN-SO Somalia
- ASN-NE Niger
- ASN-FO Faroe Islands
- ASN-BN Brunei Darussalam
- ASN-BB Barbados
- ASN-MR Mauritania
- ASN-GP Guadeloupe
- ASN-ET Ethiopia

## 特征

- 每日自动更新
- 可靠且准确的来源

## 在代理应用中使用

## mihomo规则

<pre><code class="language-javascript">
rules:
  - RULE-SET,ASNHU,Proxy
  - RULE-SET,ASNIE,Proxy
  - RULE-SET,ASNNG,Proxy
  - RULE-SET,ASNSI,Proxy
  - RULE-SET,ASNGR,Proxy
  - RULE-SET,ASNPA,Proxy
  - RULE-SET,ASNMM,Proxy
  - RULE-SET,ASNGE,Proxy
  - RULE-SET,ASNKH,Proxy
  - RULE-SET,ASNLI,Proxy
  - RULE-SET,ASNSS,Proxy
  - RULE-SET,ASNIM,Proxy
  - RULE-SET,ASNSL,Proxy
  - RULE-SET,ASNQA,Proxy
  - RULE-SET,ASNSO,Proxy
  - RULE-SET,ASNNE,Proxy
  - RULE-SET,ASNFO,Proxy
  - RULE-SET,ASNBN,Proxy
  - RULE-SET,ASNBB,Proxy
  - RULE-SET,ASNMR,Proxy
  - RULE-SET,ASNGP,Proxy
  - RULE-SET,ASNET,Proxy

</code></pre>

## 常规配置

<pre><code class="language-javascript">
rule-providers:

  HUasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/HU/HU_ASN.yaml"
    path: ./ruleset/HU_ASN.yaml
    interval: 86400
    format: yaml

  IEasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/IE/IE_ASN.yaml"
    path: ./ruleset/IE_ASN.yaml
    interval: 86400
    format: yaml

  NGasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/NG/NG_ASN.yaml"
    path: ./ruleset/NG_ASN.yaml
    interval: 86400
    format: yaml

  SIasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/SI/SI_ASN.yaml"
    path: ./ruleset/SI_ASN.yaml
    interval: 86400
    format: yaml

  GRasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/GR/GR_ASN.yaml"
    path: ./ruleset/GR_ASN.yaml
    interval: 86400
    format: yaml

  PAasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/PA/PA_ASN.yaml"
    path: ./ruleset/PA_ASN.yaml
    interval: 86400
    format: yaml

  MMasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/MM/MM_ASN.yaml"
    path: ./ruleset/MM_ASN.yaml
    interval: 86400
    format: yaml

  GEasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/GE/GE_ASN.yaml"
    path: ./ruleset/GE_ASN.yaml
    interval: 86400
    format: yaml

  KHasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/KH/KH_ASN.yaml"
    path: ./ruleset/KH_ASN.yaml
    interval: 86400
    format: yaml

  LIasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/LI/LI_ASN.yaml"
    path: ./ruleset/LI_ASN.yaml
    interval: 86400
    format: yaml

  SSasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/SS/SS_ASN.yaml"
    path: ./ruleset/SS_ASN.yaml
    interval: 86400
    format: yaml

  IMasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/IM/IM_ASN.yaml"
    path: ./ruleset/IM_ASN.yaml
    interval: 86400
    format: yaml

  SLasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/SL/SL_ASN.yaml"
    path: ./ruleset/SL_ASN.yaml
    interval: 86400
    format: yaml

  QAasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/QA/QA_ASN.yaml"
    path: ./ruleset/QA_ASN.yaml
    interval: 86400
    format: yaml

  SOasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/SO/SO_ASN.yaml"
    path: ./ruleset/SO_ASN.yaml
    interval: 86400
    format: yaml

  NEasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/NE/NE_ASN.yaml"
    path: ./ruleset/NE_ASN.yaml
    interval: 86400
    format: yaml

  FOasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/FO/FO_ASN.yaml"
    path: ./ruleset/FO_ASN.yaml
    interval: 86400
    format: yaml

  BNasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/BN/BN_ASN.yaml"
    path: ./ruleset/BN_ASN.yaml
    interval: 86400
    format: yaml

  BBasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/BB/BB_ASN.yaml"
    path: ./ruleset/BB_ASN.yaml
    interval: 86400
    format: yaml

  MRasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/MR/MR_ASN.yaml"
    path: ./ruleset/MR_ASN.yaml
    interval: 86400
    format: yaml

  GPasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/GP/GP_ASN.yaml"
    path: ./ruleset/GP_ASN.yaml
    interval: 86400
    format: yaml

  ETasn:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Kwisma/ASN-List/refs/heads/main/country/ET/ET_ASN.yaml"
    path: ./ruleset/ET_ASN.yaml
    interval: 86400
    format: yaml

</code></pre>

## 高级配置ASN

<pre><code class="language-javascript">
rule-providers:

  HUasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/HU/HU_ASN.yaml"
    path: ./ruleset/HU_ASN.yaml

  IEasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/IE/IE_ASN.yaml"
    path: ./ruleset/IE_ASN.yaml

  NGasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/NG/NG_ASN.yaml"
    path: ./ruleset/NG_ASN.yaml

  SIasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SI/SI_ASN.yaml"
    path: ./ruleset/SI_ASN.yaml

  GRasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GR/GR_ASN.yaml"
    path: ./ruleset/GR_ASN.yaml

  PAasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/PA/PA_ASN.yaml"
    path: ./ruleset/PA_ASN.yaml

  MMasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/MM/MM_ASN.yaml"
    path: ./ruleset/MM_ASN.yaml

  GEasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GE/GE_ASN.yaml"
    path: ./ruleset/GE_ASN.yaml

  KHasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/KH/KH_ASN.yaml"
    path: ./ruleset/KH_ASN.yaml

  LIasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/LI/LI_ASN.yaml"
    path: ./ruleset/LI_ASN.yaml

  SSasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SS/SS_ASN.yaml"
    path: ./ruleset/SS_ASN.yaml

  IMasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/IM/IM_ASN.yaml"
    path: ./ruleset/IM_ASN.yaml

  SLasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SL/SL_ASN.yaml"
    path: ./ruleset/SL_ASN.yaml

  QAasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/QA/QA_ASN.yaml"
    path: ./ruleset/QA_ASN.yaml

  SOasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SO/SO_ASN.yaml"
    path: ./ruleset/SO_ASN.yaml

  NEasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/NE/NE_ASN.yaml"
    path: ./ruleset/NE_ASN.yaml

  FOasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/FO/FO_ASN.yaml"
    path: ./ruleset/FO_ASN.yaml

  BNasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/BN/BN_ASN.yaml"
    path: ./ruleset/BN_ASN.yaml

  BBasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/BB/BB_ASN.yaml"
    path: ./ruleset/BB_ASN.yaml

  MRasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/MR/MR_ASN.yaml"
    path: ./ruleset/MR_ASN.yaml

  GPasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GP/GP_ASN.yaml"
    path: ./ruleset/GP_ASN.yaml

  ETasn:
    <<: *classical
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/ET/ET_ASN.yaml"
    path: ./ruleset/ET_ASN.yaml

</code></pre>

## 高级配置CIDR

<pre><code class="language-javascript">
rule-providers:

  HUcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/HU/HU_IP.yaml"
    path: ./ruleset/HU_IP.yaml

  IEcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/IE/IE_IP.yaml"
    path: ./ruleset/IE_IP.yaml

  NGcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/NG/NG_IP.yaml"
    path: ./ruleset/NG_IP.yaml

  SIcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SI/SI_IP.yaml"
    path: ./ruleset/SI_IP.yaml

  GRcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GR/GR_IP.yaml"
    path: ./ruleset/GR_IP.yaml

  PAcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/PA/PA_IP.yaml"
    path: ./ruleset/PA_IP.yaml

  MMcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/MM/MM_IP.yaml"
    path: ./ruleset/MM_IP.yaml

  GEcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GE/GE_IP.yaml"
    path: ./ruleset/GE_IP.yaml

  KHcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/KH/KH_IP.yaml"
    path: ./ruleset/KH_IP.yaml

  LIcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/LI/LI_IP.yaml"
    path: ./ruleset/LI_IP.yaml

  SScidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SS/SS_IP.yaml"
    path: ./ruleset/SS_IP.yaml

  IMcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/IM/IM_IP.yaml"
    path: ./ruleset/IM_IP.yaml

  SLcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SL/SL_IP.yaml"
    path: ./ruleset/SL_IP.yaml

  QAcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/QA/QA_IP.yaml"
    path: ./ruleset/QA_IP.yaml

  SOcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/SO/SO_IP.yaml"
    path: ./ruleset/SO_IP.yaml

  NEcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/NE/NE_IP.yaml"
    path: ./ruleset/NE_IP.yaml

  FOcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/FO/FO_IP.yaml"
    path: ./ruleset/FO_IP.yaml

  BNcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/BN/BN_IP.yaml"
    path: ./ruleset/BN_IP.yaml

  BBcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/BB/BB_IP.yaml"
    path: ./ruleset/BB_IP.yaml

  MRcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/MR/MR_IP.yaml"
    path: ./ruleset/MR_IP.yaml

  GPcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/GP/GP_IP.yaml"
    path: ./ruleset/GP_IP.yaml

  ETcidr:
    <<: *ipcidr
    url: "https://jsd.onmicrosoft.cn/gh/Kwisma/ASN-List@main/country/ET/ET_IP.yaml"
    path: ./ruleset/ET_IP.yaml

</code></pre>