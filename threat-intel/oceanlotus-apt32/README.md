# OceanLotus (APT32) threat actor analysis

Eighteen-slide deck presented by Larry Cunningham for the Cybersecurity for Everyone course, dated 2/19/25. The title slide also contains an embedded media file; this summary covers the slide and diagram text, not the audio or video track.

The introduction describes OceanLotus, also called APT32, as a Vietnam-linked, nation-state espionage group aimed at foreign governments, journalists, and businesses, using spear-phishing and malware. The stated goals of the deck are to cover operations, motivations and techniques, and what the activity means for businesses and policymakers. A later slide says the group is a concern in Southeast Asia and beyond, and that knowing the tradecraft supports defense and policy.

Classification, motivation, and tactics are drawn as diagrams:

- Classification: nation-state APT; also known as APT32, Cobalt Kitty, and SeaLotus; origin Vietnam; described as high skill and well funded.
- Motivation: espionage against foreign governments, journalists, and businesses; tied on the slide to Vietnamese interests; industries linked to dissident movements and foreign enterprises in Vietnam.
- TTPs listed on the diagram: spear-phishing, exploiting software vulnerabilities, custom malware named as Ratsnif, Kerrdown, and Cobalt Strike, plus lateral movement and data exfiltration.

A Lockheed Martin Cyber Kill Chain slide maps those ideas onto seven stages, in the deck's words: reconnaissance (target selection and social engineering), weaponization (Ratsnif and Kerrdown), delivery (phishing emails and malicious websites), exploitation (zero-day exploits and privilege escalation), installation (backdoors and RATs), command and control, and actions on objectives (data theft, espionage, persistence).

Case studies named on the slides: foreign multinationals in Vietnam, espionage against ASEAN organizations, and attacks on dissidents and journalists. Impacts are split into intellectual-property theft and espionage on strategic industries; economic effect on foreign investment and disruption of political activism; and, as further effects, strained diplomatic relations and more defensive measures by affected countries.

Policy diagrams call out national-security risk from espionage, intelligence sharing, and both offensive and defensive capability. Response items on the next diagram are international cooperation, threat-intelligence sharing (FireEye and CrowdStrike are the examples named), stronger frameworks, and private-sector resilience. The close says the group is still active, and it recommends threat intelligence and real-time monitoring, a zero-trust model, phishing training, and international policy against nation-state campaigns. The references slide lists FireEye threat intelligence reports (2024), CrowdStrike annual threat reports (2024), Symantec APT research (2024), and government and private-sector publications (2024).

Skills and frameworks: threat-actor profiling, alias and origin tracking, TTP summary, Cyber Kill Chain mapping, and separating primary, secondary, and policy effects. Names, malware, and citations above are the ones written on the slides.

Completed as part of the Cybersecurity for Everyone course (February 2025).

- Original: [oceanlotus-apt32-threat-actor-analysis.pptx](oceanlotus-apt32-threat-actor-analysis.pptx)
