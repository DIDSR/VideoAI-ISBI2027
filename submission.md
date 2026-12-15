---
layout: default
title: Call for Papers
---

<div class="post" style="text-align: justify;">

<section class="call-intro">
  <h4 class="pageTitle" style="color: #2c3e50;">Call for Papers</h4>
  <h5 class="pageTitle" style="color: #2c3e50;">Introduction  </h5>
  <p>
  Artificial intelligence is increasingly being incorporated into medical devices that analyze continuous or sequential visual information, including endoscopy, laparoscopy and other surgical procedures, ultrasound, and video-based patient monitoring. Compared with conventional static-image AI, these systems introduce additional assessment challenges because performance may depend on temporal context, event duration, detection consistency and persistency, acquisition conditions, and long-duration operation.
</p>
  <p>
The development and evaluation of medical video AI also depend on suitable data. Real-world medical video can be difficult and costly to collect, annotate, and share, and may provide limited representation of rare events or challenging clinical conditions. Reliable development and assessment therefore require datasets that are representative of the intended use, with attention to acquisition variability, annotation quality, reference standards, and data fitness for purpose. At the same time, advances in generative AI are enabling increasingly realistic and controllable synthetic medical video. Synthetic medical video generation pipelines may leverage diffusion models, generative video foundation models, world models, simulation-based approaches, or hybrid methods to synthesize, augment, or transform medical video with controllable anatomy, pathology, instruments, procedural events, and acquisition conditions. Such pipelines may supplement real-world datasets for model development, data augmentation, robustness and stress testing, and simulation of rare or difficult-to-observe events. However, their appropriate use requires evaluation of not only visual and temporal fidelity and clinical plausibility, but also whether generated data preserve task-relevant characteristics and are fit for their intended development or assessment purpose.
</p>
  <p>
    
</p>
<h5 class="pageTitle" style="color: #2c3e50;">Rationale  </h5>
  <p>
  Together, these developments motivate assessment approaches that extend beyond conventional static-image performance measures and address temporal behavior, data quality assessment, synthetic-data generation and validation, and clinically meaningful failure modes.
</p>
  <p>
  <strong>Building on last year's workshop on assessment of medical video AI devices, this workshop broadens the scope while maintaining medical video as the central theme. It will focus on three interconnected areas: assessment of AI-enabled medical-video devices, synthetic medical-video data generation and assessment, and application and assessment of foundation models for medical video.</strong>
    Medical video AI may require evaluation at the frame, lesion, event, procedure, examination, or patient level. Because consecutive frames are highly correlated and clinically important events may occur only briefly, conventional frame-level metrics may provide an incomplete characterization of performance. Assessment may therefore consider temporal localization, detection persistence, detection delay, false-positive and alarm burden, long-duration performance, and clinically meaningful operating endpoints. Applications involving real-time image acquisition, such as AI-guided ultrasound, may additionally require evaluation of whether AI assistance improves acquisition quality or examination success.
    Reliable development and assessment require datasets that are relevant and representative of the intended use. Real-world datasets may vary across patient populations, clinical conditions, imaging systems, operators, institutions, and acquisition environments, while annotation burden and rare-event availability can limit dataset development. Assessment of real-world data quality should therefore consider factors such as representativeness, coverage, annotation quality, reference standard validity, and acquisition variability. For synthetic medical video data, additional quality dimensions warrant consideration, including congruence, coverage, constraint, completeness, compliance, comprehension, and consistency, to determine whether generated data are fit for their intended development or assessment purpose. Synthetic medical video generation pipelines represent a further emerging area for medical video AI development and assessment. These pipelines may leverage diffusion models, generative video foundation models, world models, simulation-based approaches, or hybrid methods to synthesize, augment, or transform medical video with controllable anatomy, pathology, instruments, procedural events, and acquisition conditions. Such capabilities may enable systematic generation of rare or clinically challenging scenarios that are difficult to capture in real-world datasets. Their evaluation should consider not only the quality and clinical plausibility of the generated videos, but also their utility for downstream applications such as AI training and augmentation, robustness and stress testing, rare-event evaluation, and performance assessment. Important questions include how synthetic-video generation pipelines should be validated, how well generated data preserve task-relevant spatial and temporal characteristics, and whether AI systems trained or evaluated on synthetic video generalize to real-world clinical data. These three directions are closely connected: data quality assessment and synthetic generation pipelines support the development and evaluation of medical video AI and foundation models, while performance assessment methods ensure that medical video AI systems are evaluated in a clinically meaningful and standardized way. The workshop will bring together researchers, clinicians, developers, and regulators to identify common evaluation principles, address application-specific assessment needs, and establish priorities for benchmarks and regulatory science tools.
  </p>
  <p>
    If you are working on research related to synthetic data, medical video AI, clinical deployment, or evaluation, then: <strong>Evaluation of Medical Video AI: From Acquisition to Performance Assessment and Synthetic Video Generation Pipelines</strong> is the right place for your work!
  </p>
</section>


  <!-- Main directions -->
  <section class="topics">
    <h4 style="color: #2c3e50;">Main direction that will be covered in the workshop:</h4>
    <ul>
      <li><strong>Quality Assessment for Real and Synthetic Medical Video Data</strong>: This direction focuses on the collection, characterization, and quality assessment of real-world and synthetic medical video data. Topics include but are not limited to data representativeness, diversity, and coverage across patient populations, clinical conditions, imaging systems, operators, institutions, and acquisition environments; annotation methodology, reference standards, and data provenance; rare events and clinically challenging scenarios; acquisition variability including lighting, visibility, motion, and image quality; and assessment of whether real-world data are fit for their intended development or assessment purpose. For synthetic medical video data, additional quality considerations include visual and temporal fidelity, clinical plausibility, preservation of clinically and task-relevant features, with consideration of key data-quality dimensions such as congruence, coverage, constraint, completeness, compliance, comprehension, and consistency.
</li>
      <li><strong>Assessment of AI-Enabled Medical Video Devices</strong>: This direction promotes study designs and evaluation approaches for benchmarking AI-enabled medical video applications, such as disease and lesion detection, surgical instrument and procedural understanding, and video-based patient monitoring. Topics include but are not limited to representative real-world datasets and reference standards; frame-, lesion-/event-, and patient-level metrics; temporal localization; real-time detection delay; false-positive and alarm burden; detection persistence and consistency; clinically meaningful event definitions and endpoints; lighting, visibility, motion, image-quality, and acquisition variability; validation methodologies; uncertainty and calibration; robustness and distribution-shift testing; generalizability; failure-mode characterization; and standardized assessment approaches.</li>
      <li><strong>Synthetic Medical Video Generation Pipelines and Utility Assessment</strong>: This direction focuses on the design, development, validation, and utility assessment of synthetic medical video generation pipelines for AI development and assessment. Topics include but are not limited to text-to-video, image-to-video, video-to-video, simulation-based, and hybrid generation approaches; diffusion models, generative video foundation models, and world models as generative backbones; controllable generation of anatomy, pathology, instruments, procedural events, and acquisition conditions; generation of rare events and clinically challenging scenarios; pipeline validation and comparison of generated outputs against real-world medical video; and utility assessment for downstream applications including data augmentation, robustness and stress testing, rare-event simulation, and AI performance assessment, with particular attention to whether AI systems trained or evaluated on synthetic video generalize to real-world clinical data.</li>
      
    </ul>
  </section>


<!-- Paper Format & Submission -->
<section class="paper-format">
  <h4 style="color: #2c3e50;">Paper Format &amp; Submission</h4>
  <p>
    Submissions must be anonymized, use the official
    <a href="https://biomedicalimaging.org/2026/initial-author-instructions/"
       target="_blank"
       rel="noopener">
      IEEE ISBI format
    </a>,
    and be no more than <strong>4 pages of main content</strong> plus up to <strong>1 page for Ethical Standards, Acknowledgements, and References</strong>. So, the maximum length is <strong>five pages</strong> (including this additional content). Manuscripts exceeding 5 pages will be rejected. The <strong>fifth page requires a $200 fee</strong>, which will be paid for during registration.
  </p>
  <p>
    Submit your manuscript via OpenReview:
    <a href="https://openreview.net/group?id=ieee.org/ISBI/2026/Workshop/VIDEOAI#tab-your-consoles"
       target="_blank"
       rel="noopener">
      OpenReview Submission Site
    </a>.
  </p>
</section>


  <!-- Submission Evaluation Criteria -->
  <section class="submission-guidelines">
    <h4 style="color: #2c3e50;">Submission Evaluation Criteria</h4>
    <ol>
      <li><strong>Relevance:</strong> Alignment with AI evaluation, regulatory science, or deployment challenges in healthcare.</li>
      <li><strong>Clarity & Structure:</strong> Logical organization, clear writing, and accessibility to a multidisciplinary audience.</li>
      <li><strong>Empirical Rigor:</strong> Robust measurement or validation of new or existing concepts (for empirical work).</li>
    </ol>
    <p>
      All submissions undergo a <strong>double-blind review</strong>. Please omit author names, affiliations, and
      self-identifying references. Use the official <strong>Springer LNCS</strong> format (Word & LaTeX templates provided).
    </p>
  </section>

  <!-- Important Dates -->
  <section class="important-dates">
    <h4 style="color: #2c3e50;">Important Dates (Anywhere on Earth)</h4>
    <ul>
    <li><strong>Full paper deadline:</strong> <s>Feb 15, 2026</s> March 8, 2026 </li>
    <li><strong>Notification of acceptance:</strong> <s>Feb 28, 2026</s> March 11, 2026 </li>
    <li><strong>Camera-ready deadline:</strong> March 14, 2026 (No deadline extension)</li>
    <li><strong>Workshop date:</strong> April 9, 2026</li>
    </ul>
  </section>



  <!-- Contact -->
  <section class="contact">
    <h4 style="color: #2c3e50;">Questions?</h4>
    <p>Reach us at <a href="mailto:videoai2027.isbi@gmail.com">videoai2027.isbi@gmail.com</a></p>
  </section>

  <footer style="text-align: center; margin-top: 2em;">
    <p>— Medical Video AI Assessment and Uncertainty Quantification Workshop Team</p>
  </footer>

</div>
