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