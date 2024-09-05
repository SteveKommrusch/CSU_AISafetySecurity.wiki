# NIST Overview
Coordinate and develop guidelines related to managing the safety and security of dual-use foundation models.

# Additional material

  * [GPT trustworthiness](https://proceedings.neurips.cc/paper_files/paper/2023/hash/63cb9921eecf51bfad27a99b2c53dd6d-Abstract-Datasets_and_Benchmarks.html)

# Proposals

# NIST document open for public review until June 2nd

   * [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/ipd)
Secure Software Development Practices for Generative AI and Dual-Use Foundation Models ([NIST Special Publication (SP) 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/ipd)), is designed to be used alongside the SSDF ([SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)). While the SSDF is broadly concerned with securing the software’s lines of code, the companion resource expands the SSDF to address a major concern with generative AI systems: They can be compromised with malicious training data that adversely affect the AI system’s performance.
   * Ideas for comments:
     1) Generally a good document draft and approach.
     2) PW.2.1 (independent, qualified software design review for security requiremenents being met, and risks addressed) should be *High* priority, not Medium.  This is an absolutely fundamental activity for security requirements being met by the design, and to prioritize any gaps.  Based on hundreds of such reviews over a decade of experience in systems which conducted these reviews, it is almost guaranteed that such reviews will find otherwise undiscovered high and moderate severity security requirements gaps, so the reviews are essential to prevent these important gaps from remaining.  What good are security requirements and risk modeling if the systems are not reliably assessed to determine whether those critical requirements and risks are addressed?
     3) Either this document or a future one should be expanded to include non-Generative AI (other types of AI) security.
     4) PO 3.1 relates to using tools to help insure AI security; it doesn't mention AI itself directly and it should. As AI advances, getting usage history related to AI will help us deal with more capable and more advanced models. Clearly establishing expectations that AI should be used in evaluation of newer AI should be incorporated in the document.

# NIST document open for public review until September 9th
   * [Managing Misuse Risk for Dual-Use Foundation Models](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.800-1.ipd.pdf). From the Intro: "This document provides guidelines for improving the safety, security, and trustworthiness of
dual-use foundation models (hereafter referred to as “foundation models”) consistent with the National AI Initiative Act and Executive Order 14110. Specifically, it focuses on managing the risk that such models will be deliberately misused to cause harm. The ways that foundation models can be misused continue to evolve, but they include the risks that models will facilitate the development of chemical, biological, radiological, or nuclear weapons; enable offensive cyber attacks; aid deception and obfuscation; and generate child sexual abuse material (CSAM) and non-consensual intimate imagery (NCII) of real individuals."
   * Response from Leela AI to be sent by Steve Kommrusch

As the principal investigator for Leela AI in the AISIC, I'm pleased to provide comments on the NIST AI 800-1 draft document. Leela AI works with state-of-the-art machine learning models and adds common-sense reasoning to create activity and object interaction summaries from video data. We also have ongoing research in the area of online machine learning. We believe documents such as this one are a key way for companies to communicate responsibly and ensure safe AI is being provided to consumers. As this draft is open for public response, I'd like to acknowledge Dr. Indrajit Ray, professor and associate chair with the Department of Computer Science at Colorado State University, and John Diamant, former Secure Development and Application Security Strategist with HP and acknowledged contributor to NIST IR 8151 for their contributions to this response. Overall we feel this is a strong document that outlines a good approach, and we provide the comments below for your consideration.

   At a high level, one of our goals for NIST AI 800-1 would be help the industry develop consistent metrics to the point that a market demand creates AI safety companies that provide not just testing but also tools that are relied on by companies to do internal testing. Another goal we have is to see AI used to automatically test for AI safety; we feel that as AI advances, using AI in evaluations will become critical - automatically checking a wide variety of cases and risks will be important as AI models advance and also as models are created by new companies and other organizations.

   **Include certain specifics to provide examples that illustrate concepts:** certainly NIST wants to be cautious about endorsing any specific solution or organization, but in some cases specifics can help concretize the concept. In order to help concretize metrics, we would recommend footnote 18, referenced in section 1.1, be brought up to the document level by adding the following to point "a" on line 24, page 5: "Some representative examples are: Anthropic (2023) Responsible Scaling Policy [cite], OpenAI's Preparedness Framework (Beta) [cite], DeepMind (2024) Frontier Safety Framework [cite], Magic (2024) AGI Readiness Policy [cite]." Line 9 on page 10 could be continued with "A representative example is the UK AISI report [https://www.aisi.gov.uk/work/advanced-ai-evaluations-may-update] evaluating Harmbench [https://arxiv.org/pdf/2402.04249] on several models".

   **CVE-like reporting**

   **AI automation in testing**

   **Other? New objectives beyond the 7 listed?** 