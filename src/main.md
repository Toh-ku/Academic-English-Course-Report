# Cognitive Trust, Information Verification, and Continuance Intention Among Computer Science Students Using Generative AI to Learn Course Concepts

**Zhenxuan Fei, Jiyuan Cui, Tongxun Hu, Luyang Zhang, Sicheng Song, Xurui Ren, and Ce Wang**

## Abstract

University students often question the accuracy of explanations from generative artificial intelligence (AI), yet little is known about how checking those explanations relates to cognitive trust and continued use. Focusing on computer science and related-program students learning course concepts, this study examined cognitive trust, information verification, and continuance intention, and tested whether cognitive trust showed an indirect association with continuance intention through information verification. Using convenience and snowball sampling at one university, we conducted a cross-sectional online survey anchored to each respondent’s primary AI tool in a selected course. From an analytic sample of 151 students, we computed descriptive statistics, Spearman rank correlations, and a simple mediation model. Respondents generally reported high cognitive trust and continuance intention, whereas verification frequency varied widely. Both cognitive trust and information verification correlated positively with continuance intention; however, cognitive trust showed only a weak association with information verification, and no statistically significant indirect association emerged. Instructors therefore should not assume students verify AI explanations simply because they trust a primary AI tool, and should ask what independent evidence students consult before accepting them.

*Keywords:* cognitive trust, computer science education, continuance intention, generative AI, information verification

---

## Introduction

A student asks a generative artificial intelligence (AI) chatbot why a recursive function terminates. In response, the chatbot traces the calls for one input to show how execution reaches the base case. That trace can be right even when another input loops forever. Treating one example as a general explanation hides the exact condition required for termination, so verifying the claim means comparing it against course materials and checking which inputs it covers.

Generative AI tools let students request extra examples, ask for simpler wording, or inspect code line by line. Although university students value this flexibility, many still question the accuracy of AI explanations (Chan & Hu, 2023). Early reviews of ChatGPT and other large language models in education likewise documented uneven accuracy across subjects, factual errors, and the risk of student overreliance (Kasneci et al., 2023; Lo, 2023). In computer science, that risk is subtle: a program can return the expected result for one test input, yet the explanation of why it works remains wrong.

Consulting an AI tool involves two distinct judgments: how well the tool generally explains material in a course, and whether a specific explanation is sound. Trust helps guide reliance when a system is too complex to inspect at every step (Lee & See, 2004). Even when students have enough experience to view an AI tool as dependable, they may still need support to judge a new claim.

In this study, cognitive trust refers to a student’s judgment of a primary AI tool’s competence and reliability in explaining course concepts. Information verification refers to checking an AI explanation against an independent source before accepting it. These two constructs need not move together. One student may trust a tool yet routinely compare its explanations against lecture notes, whereas another may doubt an explanation but lack the time or background to verify it. Because both patterns are plausible, cognitive trust alone tells us little about verification frequency.

Beyond evaluating a single explanation, students must decide whether to return to the same AI tool whenever an unfamiliar concept comes up. Bhattacherjee (2001) defined continuance intention as a user’s plan to keep using an information system after initial experience. Confirming that AI explanations consistently match a textbook gives a student reason to come back, whereas repeatedly correcting flawed explanations can push that decision the other way. Still, measuring verification frequency captures only how often students check, not what each check uncovers.

Prior surveys show that university students use generative AI regularly despite doubts about its accuracy, yet few studies examine cognitive trust, information verification, and continuance intention together within a specific course. It therefore remains unclear whether students who trust their primary AI tool check AI explanations more or less often, and whether information verification helps account for their plans to keep using the tool.

To address this gap, we conducted a cross-sectional online survey of students in computer science and related programs, anchoring every item to one selected course and each student’s primary AI tool for that course. By separating general cognitive trust from active checking against independent sources, we draw on the expectation-confirmation model to test whether information verification links cognitive trust to continuance intention. In practice, clarifying how these constructs relate can help computer science instructors avoid assuming that trusted AI explanations are sound and instead design coursework prompts that promote evidence-based checking. Below, we review the literature to motivate our research questions and hypotheses, outline the survey methodology, present our findings, and discuss implications for instruction.

## Literature Review

### Generative AI in University Courses

Across higher education, Chan and Hu (2023) surveyed 399 undergraduate and postgraduate students in Hong Kong and found that learners appreciated personalized support yet remained concerned about accuracy and privacy. Studies within computing programs offer a closer look at course-level practices. Among 430 computer science master’s students in the United Kingdom, Singh et al. (2023) found broad familiarity with ChatGPT alongside infrequent academic use and a demand for clearer institutional guidance.

High adoption can also coexist with widespread skepticism. Bikanga Ada (2024) reported that 87.8% of 335 surveyed computing students used ChatGPT weekly, yet 57.4% distrusted the information it provided. Because those figures come from separate items, they cannot show whether skeptical students consulted independent sources before accepting a specific AI explanation. Answering that question requires measuring information verification separately from cognitive trust and usage frequency.

### Cognitive Trust in a Specific Tool

Research on trust in technology focuses on what a system can do and how consistently it performs a specific task (McKnight et al., 2011). In a review of empirical studies on human trust in AI, Glikson and Woolley (2020) similarly separated cognitive trust, grounded in perceived reliability and transparency, from emotional trust, noting that trust in AI shifts across systems and tasks.

Following this work, we defined cognitive trust as course- and tool-specific competence and reliability, excluding emotional attachment or general attitudes toward AI, and anchored all ratings to one selected course and primary AI tool. A student may trust a chatbot to explain a familiar data structure yet remain hesitant about its account of concurrent execution; asking about AI in general would mask that difference. Even narrow trust ratings, however, cannot reveal whether a student’s confidence matches the accuracy of AI explanations. Unlike trust calibration experiments that compare user judgments against system accuracy on individual tasks (Zhang et al., 2020), this survey operationalized cognitive trust by asking students to rate the primary AI tool’s competence and reliability without testing its explanations.

### Information Verification and Reliance

Research on online information draws a sharp line between perceived credibility and verification behavior. Controlling for age and education, Flanagin and Metzger (2000, pp. 531–532) found that verification effort varied by topic and correlated only weakly with perceived credibility (*r* = .08), suggesting that credibility judgments and checking operate largely independently. Metzger (2007) likewise documented the challenges users face in judging online information and stressed consulting independent evidence rather than relying on surface cues. Chatbots present a parallel problem: asking for a second explanation may clarify a confusing point, but agreement between two AI explanations provides no independent evidence for the underlying claim.

Verification also varies across AI-assisted tasks because checking demands cognitive effort. Experimental work by Bansal et al. (2021) showed that plausible AI explanations increased acceptance even when recommendations were wrong. In a related experiment, Buçinca et al. (2021) found that cognitive forcing functions prompting users to deliberate reduced overreliance on faulty AI suggestions, though participants rated the most effective designs less favorably. Because those experiments examined decisions under controlled conditions, they leave open how often students verify AI explanations during everyday coursework. Building on this distinction, we operationalized information verification as how often students consult independent sources, such as textbooks, instructor materials, or other credible references, rather than prompt an AI tool again.

### Continuance Intention and the Proposed Associations

Bhattacherjee (2001) distinguished initial system adoption from continuance intention, the decision to keep using a system after early experience. Surveying 607 adult ChatGPT users, Choudhury and Shamszare (2023) observed positive associations among trust, intention to use the tool, and reported use. Because their respondents used ChatGPT for general tasks, those relationships may look different in a course setting where students can compare AI explanations against assigned readings.

Prior work on trust and reliance points to competing possibilities for how cognitive trust relates to information verification. Credibility judgments and checking often operate largely independently (Flanagin & Metzger, 2000, pp. 531–532), and students who trust a tool may feel little need to inspect a fluent explanation. Yet those who view a tool as dependable may also bring harder course concepts to it, creating more occasions to consult textbooks or lecture notes. To evaluate that second mechanism and establish a directional baseline for the proposed indirect path, we predicted a positive association between cognitive trust and information verification (H1). We further expected students who judged their primary AI tool reliable to report stronger continuance intention (H2).

Under the expectation-confirmation model, continuance intention depends on satisfaction and perceived usefulness after initial use (Bhattacherjee, 2001). When students can resolve a doubt by checking a textbook, they may still view the AI tool as useful even if an explanation needs correction. We therefore predicted a positive association between information verification and continuance intention (H3). Taken together, H1 and H3 imply a positive indirect association between cognitive trust and continuance intention through information verification (H4).

### Research Questions and Hypotheses

Drawing on research on trust in technology and AI (Glikson & Woolley, 2020; Lee & See, 2004; McKnight et al., 2011), online verification (Flanagin & Metzger, 2000; Metzger, 2007), and the expectation-confirmation model (Bhattacherjee, 2001), we posed three research questions and four hypotheses. Every question was anchored to each student’s primary AI tool in a selected course:

- *RQ1.* What levels of cognitive trust, information verification, and continuance intention do students report for their primary AI tool?
- *RQ2.* Is cognitive trust positively associated with information verification (H1) and with continuance intention (H2)?
- *RQ3.* Is information verification positively associated with continuance intention (H3), and is there a positive indirect association between cognitive trust and continuance intention through information verification (H4)?

Figure 1 summarizes the proposed associations tested in this study.

**Figure 1**

*Hypothesized Associations Among Cognitive Trust, Information Verification, and Continuance Intention*

![Conceptual model of hypothesized associations among cognitive trust, information verification, and continuance intention.](images/figure1.png)

*Note.* Paths *a*, *b*, and *c′* correspond to H1, H3, and H2, respectively; *ab* denotes the proposed indirect association (H4). Arrows show the order specified in the model rather than causal direction.

## Methods and Materials

### Research Design and Participants

We used a cross-sectional online survey at one university as part of a supervised course project. This quantitative design allowed us to describe students’ course-specific ratings of cognitive trust, information verification, and continuance intention (RQ1) and to test pairwise and indirect associations among these constructs (RQ2 and RQ3). Because all variables were measured at the same time, the design supports inferences about statistical association rather than temporal order or causality.

To be eligible, participants had to be at least 18 years old and enrolled in computer science or a related program, such as software engineering, artificial intelligence, or cybersecurity. They also needed to have used a generative AI chatbot at least once in the previous four weeks to understand a concept in a current course.

Because no complete sampling frame of eligible students existed, we relied on convenience and snowball sampling through course groups, departmental announcements, and personal networks, asking participants to share the link with peers. Although this non-probability strategy gave us access to active AI users in computer science and related programs, it limits generalizability beyond one university. Each respondent selected the course in which they used AI most often during the previous four weeks (or the most recent course if tied). All subsequent scale items referred to that selected course and the respondent’s primary AI tool. Figure 2 shows how 170 submissions were screened to produce the analytic sample of 151 students.

**Figure 2**

*Screening and Selection of Survey Responses*

![Screening and selection flow from 170 submissions to the analytic sample of 151 students.](images/figure2.png)

*Note.* Retention and exclusion percentages use all 170 submissions as the denominator. Pre-survey wording review (*n* = 8) and online pilot (*n* = 17) responses were excluded from the main analysis.

### Instruments and Measurement

Table 1 outlines the four sections of the questionnaire analyzed here (see the Appendix for the full Chinese questionnaire). Screening items (S1–S4) verified eligibility and informed consent, and Part A anchored all later ratings to one selected course and the student’s primary AI tool, including its product name and, when known, its model or version. Parts B through D assessed the three core constructs on five-point Likert scales.

**Table 1**

*Questionnaire Structure*

| Part | Content | Items | Response format |
| :---: | :--- | :---: | :--- |
| A | Course and AI tool | – | Background items |
| B | Cognitive trust | 4 | Agreement, 1 to 5 |
| C | Information verification | 4 | Frequency, 1 to 5 |
| D | Continuance intention | 5 | Agreement, 1 to 5 |

*Note.* Item counts refer to the three multi-item scales.

Cognitive trust was measured with four items covering perceived accuracy, competence, reliability, and overall trust in the tool’s explanations. We adapted items from established scales of trust in automation, technology (Jian et al., 2000; Lee & See, 2004; McKnight et al., 2011), and ChatGPT (Choudhury & Shamszare, 2023), framing each around the primary AI tool in the selected course.

For continuance intention, we adapted five items from Bhattacherjee’s (2001) continuance scale to reflect future use of the same tool for learning course concepts. These items asked about plans to keep using the tool, use it frequently in the coming semester, and retain it as a primary study resource. Both cognitive trust and continuance intention were rated from 1 (*strongly disagree*) to 5 (*strongly agree*).

Information verification was assessed with four items asking how often students checked AI explanations against independent sources before accepting them. Specifically, the items covered consulting independent sources, comparing explanations with a textbook or instructor materials, searching for other credible references, and checking key claims. Adapted from prior work on information credibility and verification (Flanagin & Metzger, 2000; Metzger, 2007), this scale used anchors from 1 (*never*) to 5 (*always*). We excluded follow-up prompts to the same AI tool and comparisons across chatbots because agreement across AI explanations does not provide independent evidence.

Because the source instruments were published in English, the research team adapted all items into Chinese for the local course context and reviewed them for relevance, clarity, and order. Eight students from the target population evaluated the Chinese wording and suggested minor phrasing adjustments. Next, 17 students completed a full online pilot in approximately five minutes to test the screening logic and platform settings. All pilot responses were excluded from the main analysis. For each construct, we averaged item ratings to produce a scale score ranging from 1 to 5 for each participant.

### Data Collection and Ethical Considerations

We collected data in Chinese on Wenjuanxing (问卷星) from November 10 to 20, 2026, distributing recruitment notices with a survey link and QR code. Before starting, participants read an overview covering the study’s purpose, eligibility rules, voluntary nature, and expected completion time.

Four ethical safeguards governed data collection. Respondents had to provide electronic informed consent before entering the survey, and participation remained voluntary; respondents could exit at any point before submitting. No personal identifiers, such as names, student numbers, phone numbers, or email addresses, were recorded; the notice therefore explained that anonymous responses could not be withdrawn once submitted because individual entries could not be traced. Finally, all exported files were stored on a password-protected device accessible only to the research team.

### Data Analysis

Blank responses and “unable to judge” selections were treated as missing, and we analyzed only complete 13-item scale records without imputation. Because the items were adapted into Chinese for this course setting, we first assessed measurement quality (Boateng et al., 2018). Internal consistency was examined via corrected item–total correlations and per-scale Cronbach’s alpha (Cronbach, 1951). Next, we evaluated factorability and factor structure with the Kaiser–Meyer–Olkin (KMO) measure of sampling adequacy, Bartlett’s test of sphericity, parallel analysis based on principal-component eigenvalues (Horn, 1965), and principal axis factoring with promax rotation (Fabrigar et al., 1999).

Figure 3 maps the analytic plan onto the three research questions. To answer RQ1, we summarized each construct using its mean, standard deviation, median, and quartiles. To test H1–H3 (RQ2 and the first part of RQ3), we computed Spearman rank correlations because Likert-based scale scores may depart from normality and rank correlations capture monotonic associations without assuming linearity (Schober et al., 2018). All correlation tests were two-sided (α = .05), paired with percentile 95% confidence intervals (CIs) from 5,000 bootstrap resamples.

To test H4 (the second part of RQ3), we estimated a simple mediation model with PROCESS Model 4 in SPSS 26 (Hayes, 2018). Treating scale scores as continuous variables in ordinary least squares (OLS) regression yielded unstandardized regression coefficients in scale points, and we applied 5,000 nonparametric bootstrap resamples (bias-corrected 95% CIs) across all model paths and the indirect product (*ab*) to avoid normality assumptions. In this model, path *a* estimates differences in information verification per one-point difference in cognitive trust, and path *b* estimates the association between information verification and continuance intention after adjusting for cognitive trust. Given the cross-sectional design, the model evaluates statistical indirect association rather than temporal mediation (Maxwell & Cole, 2007).

**Figure 3**

*Analysis Plan for the Three Research Questions*

![Three-stage analytic workflow mapping data screening, measurement checks, and statistical tests to RQ1 through RQ3.](images/figure3.png)

*Note.* KMO = Kaiser–Meyer–Olkin; PAF = principal axis factoring; OLS = ordinary least squares; CI = confidence interval.

## Results

### Sample Screening and Measurement Quality

Of the 170 submissions, 19 were excluded during screening: 9 from outside target programs, 5 with no relevant AI use, 2 with missing core scale items, 2 duplicates, and 1 without consent. This screening yielded an analytic sample of 151 students (88.8% retention; Figure 2). All retained records were complete across the 13 scale items, and responses spanned the full 1-to-5 range. Corrected item–total correlations ranged from .64 to .78, and Cronbach’s alpha exceeded .80 on every scale, from .83 for information verification to .89 for continuance intention (Table 2).

Sampling adequacy and factorability were well supported: KMO was .86, and Bartlett’s test of sphericity was significant, χ²(78) = 995.92, *p* < .001. Parallel analysis indicated three factors, and every item loaded most strongly on its intended construct, with absolute primary loadings from .63 to .92. Still, the third eigenvalue (1.368) exceeded the 95th-percentile threshold of 1.357 (from 1,000 permutations) by just 0.011. We therefore treated the evidence for a three-factor structure as preliminary.

**Table 2**

*Scale Scores and Internal Consistency*

| Construct | *M* | *SD* | *Mdn* | Q1–Q3 | α |
| :--- | ---: | ---: | ---: | :---: | ---: |
| Cognitive trust | 3.65 | 0.94 | 3.75 | 3.13–4.50 | .85 |
| Information verification | 3.26 | 0.98 | 3.25 | 2.75–4.00 | .83 |
| Continuance intention | 3.57 | 0.94 | 3.60 | 3.00–4.20 | .89 |

*Note.* *N* = 151. *M* = mean. *SD* = standard deviation. *Mdn* = median. Q1 and Q3 are the lower and upper quartiles. α denotes Cronbach’s alpha.

### Descriptive Statistics

For RQ1, students generally reported positive cognitive trust in their primary AI tool (*M* = 3.65, *Mdn* = 3.75) and strong continuance intention (*M* = 3.57, *Mdn* = 3.60; Table 2; Figure 4A). The middle 50% of scale scores spanned 3.13 to 4.50 for cognitive trust and 3.00 to 4.20 for continuance intention.

Verification frequency was more dispersed (*M* = 3.26, *Mdn* = 3.25; Figure 4B). Among the 151 students, 49 (32.5%) scored below 3, 55 (36.4%) scored at least 3 but below 4, and 47 (31.1%) scored 4 or higher. Because the information verification items measured frequency rather than agreement, these scores cannot be compared directly with ratings on the other two scales.

**Figure 4**

*Scale Score Summaries and Distribution of Information Verification Frequency*

![Two-panel figure showing construct score summaries in Panel A and verification frequency tiers in Panel B for the analytic sample of 151 students.](images/figure4.png)

*Note.* *N* = 151. Panel A shows means (*M*) ± standard deviations (*SD*), medians (*Mdn*), and interquartile ranges (IQR; Q1–Q3); the dashed divider separates agreement scales from the frequency scale. Panel B groups information verification scores into three frequency tiers.

### Pairwise and Indirect Associations

Table 3 and Figure 5A summarize the Spearman rank correlations for RQ2 and RQ3. Cognitive trust correlated only weakly with information verification (ρ = .133, *p* = .104), and its 95% confidence interval included zero, leaving H1 unsupported. By contrast, cognitive trust correlated positively with continuance intention (ρ = .535, *p* < .001), supporting H2. Information verification also correlated positively with continuance intention (ρ = .220, *p* = .007), supporting H3.

**Table 3**

*Spearman Rank Correlations*

| Hypothesis and pair | ρ | 95% CI | *p* | Supported |
| :--- | ---: | :---: | ---: | :---: |
| H1. Trust–verification | .133 | [−.026, .285] | .104 | No |
| H2. Trust–intention | .535 | [.405, .643] | < .001 | Yes |
| H3. Verification–intention | .220 | [.055, .383] | .007 | Yes |

*Note.* *N* = 151. Trust, verification, and intention refer to cognitive trust, information verification, and continuance intention, respectively. CI = confidence interval. Percentile 95% CIs are based on 5,000 bootstrap resamples.

Table 4 and Figure 5B present the unstandardized regression coefficients from the simple mediation model for the second part of RQ3. Whereas the rank correlations in Table 3 capture the ordering of students’ scores, these coefficients express differences in scale points. A path *a* estimate of 0.111, for instance, indicates that a one-point difference in cognitive trust corresponded to an estimated difference of 0.111 points in information verification.

Adjusting for information verification reduced the cognitive trust coefficient only slightly, from 0.559 to 0.542. The resulting indirect association was small (*ab* = 0.017), and its bias-corrected 95% CI [−0.003, 0.062] included zero, leaving H4 unsupported. As cross-sectional estimates, these paths describe statistical associations rather than a causal sequence.

**Table 4**

*Regression Estimates for the Proposed Indirect Association*

| Path | Estimate | *SE* | 95% CI |
| :--- | ---: | ---: | :---: |
| Trust to verification (*a*) | 0.111 | 0.078 | [−0.039, 0.267] |
| Verification to intention (*b*) | 0.156 | 0.069 | [0.022, 0.291] |
| Total association (*c*) | 0.559 | 0.069 | [0.423, 0.695] |
| Direct association (*c′*) | 0.542 | 0.067 | [0.411, 0.672] |
| Indirect association (*ab*) | 0.017 | 0.016 | [−0.003, 0.062] |

*Note.* *N* = 151. Trust, verification, and intention refer to cognitive trust, information verification, and continuance intention, respectively. Estimates are unstandardized. Path *b* adjusts for cognitive trust, and *c′* adjusts for information verification. Standard errors (*SE*s) and bias-corrected 95% confidence intervals (CIs) are based on 5,000 bootstrap resamples.

**Figure 5**

*Pairwise Spearman Correlations and Simple Mediation Path Estimates*

![Two-panel figure showing Spearman rank correlations with 95% bootstrap confidence intervals in Panel A and unstandardized PROCESS Model 4 path estimates in Panel B.](images/figure5.png)

*Note.* *N* = 151. Trust, verification, and intention refer to cognitive trust, information verification, and continuance intention, respectively. Panel A displays percentile 95% bootstrap CIs (5,000 resamples). Panel B displays unstandardized estimates and bias-corrected 95% bootstrap CIs (5,000 resamples); n.s. = not statistically significant.

To inspect the weak trust–verification link further, we examined verification frequency among the 64 students scoring at least 4.00 on cognitive trust (Figure 6A). Within this high-trust subgroup, 10 students (15.6%) scored 2.50 or lower (clearly below the scale midpoint of 3), 29 (45.3%) scored between 2.51 and 3.99, and 25 (39.1%) scored 4.00 or higher. Among the remaining 87 respondents scoring below 4.00 on cognitive trust, 22 (25.3%) scored 4.00 or higher on information verification (Figure 6B).

**Figure 6**

*Divergence in Information Verification Among High-Trust Respondents*

![Two-panel figure showing the breakdown of verification frequency among the 64 high-trust respondents in Panel A and a comparison of frequent verification rates by cognitive trust level in Panel B.](images/figure6.png)

*Note.* *N* = 151. Panel A divides the high cognitive trust subgroup (scores ≥ 4.00; *n* = 64) by information verification score. Panel B compares the proportion reporting frequent verification (scores ≥ 4.00) between high-trust (*n* = 64) and lower-trust (*n* = 87) respondents.

## Discussion

### Divergence Between Cognitive Trust and Information Verification

Cognitive trust aligned far more closely with continuance intention than with information verification. Just as Choudhury and Shamszare (2023) found a positive link between trust and intended ChatGPT use in general tasks, our respondents who viewed their primary AI tool as reliable generally planned to use it again in the selected course. Measuring information verification separately let us distinguish returning to an AI tool from checking a particular explanation and showed that cognitive trust told us little about how often students checked AI explanations.

This divergence was evident even among students reporting high cognitive trust (Figure 6): nearly one in six rarely verified AI explanations (2.50 or lower), whereas roughly two in five checked routinely (4.00 or higher). Across the analytic sample, the confidence interval for the trust–verification correlation spanned both zero and modest positive values, helping explain why H1 received little support.

Experimental findings on AI overreliance point to one possible mechanism. Bansal et al. (2021) found that plausible AI explanations made users more willing to accept recommendations even when those recommendations were wrong, whereas prompting users to weigh evidence can curb overreliance (Buçinca et al., 2021). In a course setting, a fluent chatbot explanation may similarly discourage students from checking. Conversely, students who trust a tool may bring harder problems to it and thus have more occasions to seek independent evidence. Unlike controlled experiments that tracked the accuracy of individual decisions, our survey captured how often students consulted independent sources without measuring task difficulty or testing whether they caught errors, leaving both accounts tentative.

This distinction between frequency and effectiveness also aligns with prior survey evidence in computing education. Bikanga Ada (2024) found that frequent ChatGPT use and doubts about accuracy were both widespread among computing students. Interpreting our ratings similarly requires separating how often students check from how effectively they do so. Consulting a textbook can mean checking only a familiar example, overlooking a condition in a definition, or catching a mistake, yet all three actions can produce the same verification frequency score.

### Role of Information Verification in Continuance Intention

The positive correlation between information verification and continuance intention may reflect the practical value students see in checking AI explanations. Alternatively, students who plan to keep using generative AI may simply engage more actively with course materials. Our survey did not measure engagement, perceived usefulness, or satisfaction, even though the latter two constructs anchor Bhattacherjee’s (2001) expectation-confirmation model.

Separating H3 from H4 highlights how the two paths in the simple mediation model behaved differently. Information verification remained positively associated with continuance intention after adjusting for cognitive trust (*b* = 0.156), yet the trust–verification path was weak (*a* = 0.111), leaving a small indirect product (*ab* = 0.017) whose confidence interval included zero. Even a more precise estimate would not settle temporal order: repeatedly confirming that AI explanations match a textbook could strengthen cognitive trust over time rather than follow from it.

### Implications for Computer Science Instruction

Together, the weak trust–verification link (H1) and the positive association between information verification and continuance intention (H3) carry a clear instructional lesson. Instructors should not assume that students who trust a primary AI tool verify its explanations, nor should they view verification as discouraging productive AI use. Consistent with work on cognitive forcing prompts (Buçinca et al., 2021) and verification against independent sources (Metzger, 2007), brief structured checks can fit directly into existing coursework. Instructors might provide a short passage from a textbook or lecture notes and ask which part supports or contradicts an AI explanation. They should also remind students that re-querying the same chatbot or another one supplies no independent evidence because two models can make the same error.

Consider a chatbot that claims a recursive function terminates for every nonnegative integer because execution stops at 0. Suppose each recursive call subtracts 2 from the input and 0 is the only base case. An input of 4 traces cleanly to 0, whereas an input of 3 generates 3, 1, −1, and so on without ever hitting the base case. Comparing both traces with the definition in lecture notes helps students spot the missing restriction to even inputs, turning the odd input into a counterexample (Figure 7). Whether such exercises improve learning lies beyond the scope of this survey.

**Figure 7**

*Illustrative Coursework Verification Task for Testing an AI Termination Claim*

![Diagram contrasting a single confirming trace for n = 4 against an independent counterexample check for n = 3 on a recursive function subtracting 2 until 0.](images/figure7.png)

*Note.* This illustrative example shows how checking an AI explanation against course definitions and boundary inputs exposes a missing precondition that a single worked trace conceals.

### Limitations

Several limitations bound these findings. Convenience and snowball sampling at a single university may have attracted students with stronger interest in generative AI, limiting generalizability. Self-reports are also vulnerable to recall error and social desirability, so respondents may overstate how often they check AI explanations. Measuring all three constructs in one questionnaire can inflate shared-method covariance, and the cross-sectional design cannot establish whether information verification precedes or follows cognitive trust. Because the confidence interval for the indirect association included zero as well as positive values, a small indirect link cannot be ruled out.

Although the information verification scale captured how often students consulted independent sources, the present analysis did not examine which sources they used, what barriers deterred checking, or whether their checks caught errors. Pairing frequency ratings with direct observation of verification strategies and error detection would clarify how checking works in practice.

Measurement limitations also warrant caution. Because the third eigenvalue barely exceeded the parallel analysis threshold and primary loadings alone do not rule out cross-loadings, a separate sample is needed to test factor distinctiveness more rigorously. In addition, adapting English items into Chinese leaves their equivalence to the source instruments uncertain.

Finally, because respondents anchored their ratings to different primary AI tools and did not have to specify unknown model versions, these findings cannot speak to the accuracy of any individual model. Because we measured continuance intention only once, we also did not observe whether students returned to their primary AI tool later in the term.

## Conclusion

Students in computer science and related programs generally reported high cognitive trust in their primary AI tool and strong continuance intention, whereas verification frequency varied widely. Both cognitive trust and information verification correlated positively with continuance intention, yet cognitive trust was only weakly associated with information verification, and the data offered little support for an indirect association through information verification. Even among students with high cognitive trust, verification habits ranged from infrequent to routine.

For instruction, these findings indicate that asking what independent evidence students consult before accepting an AI explanation is more informative than relying on their confidence in the tool. Having students compare a specific AI claim against a course definition or counterexample offers a practical way to build information verification into regular coursework.

Because self-reports from one university cannot establish temporal order or show whether students catch errors, longitudinal and observational follow-up is needed. Future studies could assess cognitive trust before a learning task, track which independent sources students consult and whether they catch flawed AI explanations, and observe continued use on subsequent problems.

## Declaration of Generative AI Use

During the preparation of this manuscript, the authors used ChatGPT to help integrate drafted sections, refine English wording, and check grammar and spelling. After using this tool, the authors reviewed, verified, and edited all content as needed and take full responsibility for the accuracy, analysis, and integrity of the manuscript. Generative AI was not used to generate or alter research data or statistical results.

---

## References

Bansal, G., Wu, T., Zhou, J., Fok, R., Nushi, B., Kamar, E., Ribeiro, M. T., & Weld, D. (2021). Does the whole exceed its parts? The effect of AI explanations on complementary team performance. In Y. Kitamura, A. Quigley, K. Isbister, T. Igarashi, P. Bjørn, & S. M. Drucker (Eds.), *Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems* (Article 81, pp. 1–16). Association for Computing Machinery. https://doi.org/10.1145/3411764.3445717

Bhattacherjee, A. (2001). Understanding information systems continuance: An expectation-confirmation model. *MIS Quarterly, 25*(3), 351–370. https://doi.org/10.2307/3250921

Bikanga Ada, M. (2024). It helps with crap lecturers and their low effort: Investigating computer science students’ perceptions of using ChatGPT for learning. *Education Sciences, 14*(10), Article 1106. https://doi.org/10.3390/educsci14101106

Boateng, G. O., Neilands, T. B., Frongillo, E. A., Melgar-Quiñonez, H. R., & Young, S. L. (2018). Best practices for developing and validating scales for health, social, and behavioral research: A primer. *Frontiers in Public Health, 6*, Article 149. https://doi.org/10.3389/fpubh.2018.00149

Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). To trust or to think: Cognitive forcing functions can reduce overreliance on AI in AI-assisted decision-making. *Proceedings of the ACM on Human-Computer Interaction, 5*(CSCW1), Article 188. https://doi.org/10.1145/3449287

Chan, C. K. Y., & Hu, W. (2023). Students’ voices on generative AI: Perceptions, benefits, and challenges in higher education. *International Journal of Educational Technology in Higher Education, 20*(1), Article 43. https://doi.org/10.1186/s41239-023-00411-8

Choudhury, A., & Shamszare, H. (2023). Investigating the impact of user trust on the adoption and use of ChatGPT: Survey analysis. *Journal of Medical Internet Research, 25*, Article e47184. https://doi.org/10.2196/47184

Cronbach, L. J. (1951). Coefficient alpha and the internal structure of tests. *Psychometrika, 16*(3), 297–334. https://doi.org/10.1007/bf02310555

Fabrigar, L. R., Wegener, D. T., MacCallum, R. C., & Strahan, E. J. (1999). Evaluating the use of exploratory factor analysis in psychological research. *Psychological Methods, 4*(3), 272–299. https://doi.org/10.1037/1082-989x.4.3.272

Flanagin, A. J., & Metzger, M. J. (2000). Perceptions of internet information credibility. *Journalism & Mass Communication Quarterly, 77*(3), 515–540. https://doi.org/10.1177/107769900007700304

Glikson, E., & Woolley, A. W. (2020). Human trust in artificial intelligence: Review of empirical research. *Academy of Management Annals, 14*(2), 627–660. https://doi.org/10.5465/annals.2018.0057

Hayes, A. F. (2018). *Introduction to mediation, moderation, and conditional process analysis: A regression-based approach* (2nd ed.). Guilford Press.

Horn, J. L. (1965). A rationale and test for the number of factors in factor analysis. *Psychometrika, 30*(2), 179–185. https://doi.org/10.1007/bf02289447

Jian, J.-Y., Bisantz, A. M., & Drury, C. G. (2000). Foundations for an empirically determined scale of trust in automated systems. *International Journal of Cognitive Ergonomics, 4*(1), 53–71. https://doi.org/10.1207/s15327566ijce0401_04

Kasneci, E., Sessler, K., Küchemann, S., Bannert, M., Dementieva, D., Fischer, F., Gasser, U., Groh, G., Günnemann, S., Hüllermeier, E., Krusche, S., Kutyniok, G., Michaeli, T., Nerdel, C., Pfeffer, J., Poquet, O., Sailer, M., Schmidt, A., Seidel, T., . . . Kasneci, G. (2023). ChatGPT for good? On opportunities and challenges of large language models for education. *Learning and Individual Differences, 103*, Article 102274. https://doi.org/10.1016/j.lindif.2023.102274

Lee, J. D., & See, K. A. (2004). Trust in automation: Designing for appropriate reliance. *Human Factors, 46*(1), 50–80. https://doi.org/10.1518/hfes.46.1.50_30392

Lo, C. K. (2023). What is the impact of ChatGPT on education? A rapid review of the literature. *Education Sciences, 13*(4), Article 410. https://doi.org/10.3390/educsci13040410

Maxwell, S. E., & Cole, D. A. (2007). Bias in cross-sectional analyses of longitudinal mediation. *Psychological Methods, 12*(1), 23–44. https://doi.org/10.1037/1082-989x.12.1.23

McKnight, D. H., Carter, M., Thatcher, J. B., & Clay, P. F. (2011). Trust in a specific technology: An investigation of its components and measures. *ACM Transactions on Management Information Systems, 2*(2), Article 12. https://doi.org/10.1145/1985347.1985353

Metzger, M. J. (2007). Making sense of credibility on the web: Models for evaluating online information and recommendations for future research. *Journal of the American Society for Information Science and Technology, 58*(13), 2078–2091. https://doi.org/10.1002/asi.20672

Schober, P., Boer, C., & Schwarte, L. A. (2018). Correlation coefficients: Appropriate use and interpretation. *Anesthesia & Analgesia, 126*(5), 1763–1768. https://doi.org/10.1213/ane.0000000000002864

Singh, H., Tayarani-Najaran, M.-H., & Yaqoob, M. (2023). Exploring computer science students’ perception of ChatGPT in higher education: A descriptive and correlation study. *Education Sciences, 13*(9), Article 924. https://doi.org/10.3390/educsci13090924

Zhang, Y., Liao, Q. V., & Bellamy, R. K. E. (2020). Effect of confidence and explanation on accuracy and trust calibration in AI-assisted decision making. In M. Hildebrandt, C. Castillo, L. E. Celis, S. Ruggieri, L. Taylor, & G. Zanfir-Fortuna (Eds.), *Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency* (pp. 295–305). Association for Computing Machinery. https://doi.org/10.1145/3351095.3372852

---

## Appendix

### Survey Questionnaire (Original Chinese Version)

*Note.* The questionnaire was administered in Chinese as reproduced below. The analyses reported in this paper are based on the screening items (S1–S4) and Parts A through D; Part E collected supplementary items not analyzed in this study.

#### 生成式 AI 与课程概念学习调查问卷

填写时间约 5 分钟 | 请在方框内勾选，填空题请在横线上作答。

本问卷了解同学们如何借助生成式人工智能（AI）理解课程概念。答案没有对错之分，请按自己的实际经历作答。

参与完全自愿，不影响课程成绩。问卷不要求填写姓名、学号或联系方式，结果仅以汇总形式用于课程论文。提交前可随时退出。提交后，我们无法识别并单独撤回您的答卷。

**参与条件与知情同意**

每题单选。以下任一题选“否”，请结束作答。

**S1** 您是否已年满 18 周岁？ ☐ 是  ☐ 否  
**S2** 您是否自愿参加本次调查？ ☐ 是  ☐ 否  
**S3** 您目前是否就读于计算机科学或相关专业，如软件工程、人工智能或网络空间安全？ ☐ 是  ☐ 否  
**S4** 近 4 周，您是否至少用过一次生成式 AI 聊天工具来理解在修课程中的概念？ ☐ 是  ☐ 否

**A 课程与最常使用的 AI 工具**

每题单选或填空。只计算为理解课程概念而使用 AI 的经历。

**A1** 您目前处于哪个学习阶段？  
☐ 本科一至二年级  ☐ 本科三年级及以上  ☐ 硕士研究生  ☐ 博士研究生

**A2** 近 4 周，您在哪门课上最常用 AI 理解概念？如有并列，选最近一次使用 AI 的课程。只填课程名。＿＿＿＿＿＿＿＿

**A3** 您在这门课上最常使用哪款 AI 工具？如有并列，选最近使用的一款。  
☐ ChatGPT  ☐ DeepSeek  ☐ 豆包  ☐ Kimi  ☐ 通义千问  ☐ 文心一言  
☐ Claude  ☐ Gemini  ☐ 其他（请填写）＿＿＿＿＿＿＿＿

**A4** 使用这款工具时，您用的是哪个模型、版本或模式？  
☐ 知道，界面显示的名称为＿＿＿＿＿＿＿＿。  
☐ 用过多个，无法确定最常用的是哪一个。  
☐ 自动选择或界面未显示  ☐ 不知道或不记得

**A5** 近 4 周，您有多少天使用这款工具理解这门课的概念？同一天只算一次。  
☐ 1–3 天  ☐ 4–7 天  ☐ 8–14 天  ☐ 15–28 天

**A6** 这段时间里，您是否发现过这款工具对这门课的概念解释有误？  
☐ 发现过  ☐ 没发现过  ☐ 不确定

**您使用这款工具的经历**

请以 A2 的课程和 A3 的工具为准。每行单选。记不清或难以判断时选“无法判断”。

**B 认知信任**

根据近 4 周的经历，您在多大程度上同意以下说法？  
1 非常不同意  2 不同意  3 既不同意也不反对  4 同意  5 非常同意

| 题项 | 1 | 2 | 3 | 4 | 5 | 无法判断 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** 这款工具对这门课的概念解释通常是准确的。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **T2** 这款工具有能力解释这门课所涉及的概念。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **T3** 在解释这门课的概念时，这款工具是可靠的。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **T4** 总体而言，我信任这款工具对这门课概念的解释。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

**C 信息核验**

近 4 周，在接受这款工具的解释前，您采取以下做法的频率如何？向同一款或另一款 AI 工具追问均不计入。没有做过的行为选 1。  
1 从不  2 很少  3 有时  4 经常  5 总是

| 题项 | 1 | 2 | 3 | 4 | 5 | 无法判断 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **V1** 我用 AI 回答以外的独立来源核对解释。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V2** 我把解释与教材或老师提供的课程资料作比较。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V3** 我另外查找可靠资料，核对解释是否准确。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V4** 我查阅独立来源，确认解释中的关键说法是否有依据。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

**D 持续使用意愿**

请考虑今后使用同一款工具的打算。您在多大程度上同意以下说法？  
1 非常不同意  2 不同意  3 既不同意也不反对  4 同意  5 非常同意

| 题项 | 1 | 2 | 3 | 4 | 5 | 无法判断 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **CI1** 我打算继续用这款工具理解这门课的概念。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **CI2** 下次在这门课上遇到陌生概念时，我打算再次使用这款工具。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **CI3** 下学期，我打算经常用这款工具学习课程内容。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **CI4** 今后遇到课程问题时，我打算用这款工具解答其中的大部分问题。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **CI5** 我打算继续把它作为学习课程概念的主要工具之一。 | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

**E 核验渠道与障碍**

请回想近 4 周在上述课程中使用这款工具的经历。E1 至 E3 均可多选。如果选择某题的最后一项，请勿再选该题的其他选项。

**E1** 您实际使用过哪些独立来源来核对这款工具的解释？  
☐ 讲义、课件或课堂笔记  
☐ 教材  
☐ 官方技术文档  
☐ 学术或教学资源，如论文或高校网站  
☐ 同学  
☐ 任课教师或助教  
☐ 其他来源（请填写）＿＿＿＿＿＿＿＿  
☐ 我没有使用过独立来源。

**E2** 您是否用过以下方式进一步核对 AI 的解释？（与独立来源分开记录）  
☐ 请同一款 AI 工具重新解释或检查原来的解释。  
☐ 向另一款 AI 工具提问，并比较两者的解释。  
☐ 以上两种方式都没有用过。

**E3** 哪些情况曾使您减少或放弃核验？  
☐ 核验太费时间。  
☐ 即使找到了资料，我也很难判断资料的内容是否可靠。  
☐ 我很难找到可靠的资料。  
☐ AI 的解释看起来可信。  
☐ 我觉得这是个常规问题，无需每次核验。  
☐ 其他原因（请填写）＿＿＿＿＿＿＿＿  
☐ 我没有遇到核验障碍。

**E4** 选答题  
请简述一次您核验或没有核验 AI 解释的经历。您当时为什么这样做？请勿填写姓名、其他身份信息或聊天原文。  
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿  
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿  
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿

问卷到此结束，感谢您的参与。
