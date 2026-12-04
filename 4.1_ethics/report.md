# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `Yogendra`, `pappu`, `Bijay`
- Roles (first half → second half):  
  - Research Lead: `Name` → `Name`  
  - Discussion Lead: `Name` → `Name`  
  - Scribe & Synthesiser: `Name` → `Name`

## 1) Case Summary (≤150 words)
-

- **One-sentence summary:**  
 **Case title:** `Smart Home Device Incident & Data Access`
- **Key context & facts (bullet points):**
  - HomeSphere devices upload audio only when a wake word is detected.
  - Police request 48 hours of audio recordings after a burglary.

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:** 
1.HomeSphere: Accountable for the legal processing of customer data, upholding customer trust and the appropriate response to police requests.
2.Device Owner: Has privacy rights and may be concerned about exposing private family conversations.
3.Police: Need relevant evidence to investigate the bulgary and identify the offender.
- **Secondary:**
- HomeSphere engineers: Responsible for retrieving, filtering, and securely transferring the requested data.
- Privacy and legal team: Must assess the legal request, data protection requirements, and privacy risks.
- Future customers: May lose trust in smart home technology if their private recordings are shared too broadly.

## 3) Issues Identified
- **Legal** (e.g., data protection, discrimination, safety, IP):  
  - Data Protection
  - Data Minimisation
  - Confidentiality
- **Ethical** (e.g., fairness, autonomy, accountability, transparency):  
  - Privacy
  - Autonomy
  - Accountability
- **Social** (e.g., societal impact, accessibility, digital divide, public trust):  
  - Public trust
  - Public safety
  - social impact

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**
- UK GDPR- Data protection principles
Relevant principles include lawfulness, fairness, transparency, data minimisation and security.
[https://www.legislation.gov.uk/eur/2016/679/article/6?](url)
  - UK GDPR- Lawfulness of Processing
[https://www.legislation.gov.uk/eur/2016/679/article/5?](Associatio for computing machinery ())
- **Professional codes (ACM/IEEE):**  
  - ACM Code of Ethics - Section 1.6: Respect Privacy
  Computing professionals must respect privacy and use personal information only for legimate purposes.
  [https://www.acm.org/code-of-ethics?](url)
- IEEE Code of Ethics - Principle 1
Professionals should protect privacy, act responsibly and consider the walfare of public>
[https://ieee-cas.org/about/ieee-code-ethics?](url)
- **Similar cases / precedents:**  
  - State of Arkansas v. James Andrew Bates (2016-2017)
  In this case, police requested recordings from an Amazon Echo smart speaker during a murder invesigation. Amazon initially challenged the request, raising concerns about privacy and the scope of the warrant. The device owner later consented to release of the data.
  [https://www.npr.org/sections/thetwo-way/2017/11/29/567305812/arkansas-prosecutors-drop-murder-case-that-hinged-on-evidence-from-amazon-echo](url)
- **Academic or news articles:**  
  - American Bar Association - Alexa, Do you have human rights?
  It discusses privacy expectations and legal questions associated with smart speaker recordings.
 [ https://www.americanbar.org/groups/business_law/resources/business-law-today/2017-july/alexa-do-you-have-rights/?](url)

## 5) Analysis & Trade-offs
- Privacy Protection
- PUblic Safety
- Customer trust
- Transparency
- Short term social consequences
- Long term social consequences
- Ethical responsibility
- Data minimisation


## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —** **Verify the legal request**
HomeSphere should have its legal team verify the authenticity, scope, and binding nature of the police request before disclosing recordings. This ensures compliance with the law and prevents unauthorised access.
- **R2 —** **Minimise data disclosure**
The company should provide only audio recordings that are directly relevant to the burglary, where legally permitted. This protects unrelated family conversations and follows the principle of data minimisation.
- **R3 —** **Protect customer privacy and transparency**
- HomeSphere should notify the device owner about the disclosure, unless legally prohibited. It should explain what data is being shared, why it is being shared, and how it will be protected.
- **R4 —** **Establish a police data request policy**
HomeSphere should develop a clear policy for future law enforcement requests, including legal review, data minimisation, privacy checks, and documentation. This will create a consistent approach.
  
## 7) Implementation Notes (optional, ≤120 words)
- HomeSphere may face risks such as unauthorised access, accidental disclosure, and legal disputes. These risks can be reduced by verifying police requests, limiting access to authorised employees, and encrypting audio files during transfer. The legal and privacy teams should review the recordings before disclosure. An audit log should record the request, decision, data shared, and personnel involved. The company should also establish a clear data retention policy and securely delete temporary copies after the permitted retention period. Regular privacy audits and staff training should be implemented. Monitoring should ensure that future police requests are handled consistently, securely, and in accordance with applicable data protection laws.

## 8) Team Reflection (≤120 words)
- Our team (Yogendra, Pappu & Bijay) worked collaboratively to analyse the Smart Home Device Incident and Data Access case. We discussed the legal, ethical, and social issues and identified the importance of balancing police investigation needs with customer privacy. Researching relevant laws, professional codes, and similar cases helped us understand the problem more clearly. Sharing different opinions improved our decision-making and allowed us to develop a balanced recommendation. We agreed that providing relevant audio snippets is preferable to releasing all recordings when legally permitted. However, we could improve our collaboration by allocating research tasks earlier, managing time more effectively, and checking our references together. This activity helped us understand the responsibilities of computing professionals in protecting personal data.

---

### References
1. Information Commissioner's Office(ICO) Sharing Personal Data with Law Enforcement Authorities: [https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/sharing-personal-data-with-law-enforcement-authorities/?](url)
2. UK Government. Data Protection Act: [https://www.legislation.gov.uk/ukpga/2018/12/contents?](url)
3. European Union. General Data: [https://www.legislation.gov.uk/eur/2016/679/article/5?](url)
4. Association for Computing Machinery (ACM). ACM Code of Ethics and Professional Conduct: https://www.acm.org/code-of-ethics?
