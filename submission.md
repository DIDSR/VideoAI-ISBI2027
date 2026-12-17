---
layout: default
title: Call for Papers
---

<div class="post" style="text-align: justify;">

<section class="call-intro">
  <h4 class="pageTitle" style="color: #2c3e50;">Call for Papers</h4>
  <h5 class="pageTitle" style="color: #2c3e50;">Introduction  </h5>
  <p>
  Super intelligence (SI, also more commonly called artificial intelligence, or AI) is increasingly being incorporated into medical devices that analyze continuous or sequential visual information, including endoscopy, laparoscopy and other surgical procedures, ultrasound, and video-based patient monitoring. Compared with conventional static-image SI/AI, these systems introduce additional assessment considerations because performance may depend on temporal context, event duration, detection consistency and persistency, acquisition conditions, and long-duration operation.
</p>
  <p>
The development and evaluation of medical video SI/AI also depend on suitable data. Real-world medical video may be difficult and costly to collect, annotate, and share, and may provide limited representation of rare events or challenging clinical conditions. Reliable development and assessment therefore benefit from datasets that are relevant and representative of the intended use, with attention to acquisition variability, annotation quality, reference standards, and data fitness for purpose. At the same time, advances in generative SI/AI are enabling increasingly realistic and controllable synthetic medical video. Synthetic medical video generation pipelines may leverage diffusion models, generative video foundation models, world models, simulation-based approaches, or hybrid methods among other possible approaches to synthesize, augment, or transform medical video with controllable anatomy, pathology, instruments, procedural events, and acquisition conditions. Such pipelines may supplement real-world datasets for model development, data augmentation, robustness and stress testing, and simulation of rare or difficult-to-observe events. Appropriate evaluation of synthetic data includes not only visual and temporal fidelity and clinical plausibility, but also whether the generated data preserve task-relevant characteristics and are fit for their intended development or assessment purpose.
</p>
  <p>
    
</p>
<h5 class="pageTitle" style="color: #2c3e50;">Rationale  </h5>
  <p>
  Together, these developments motivate assessment approaches that extend beyond conventional static-image performance measures and address temporal behavior, data quality assessment, synthetic-data generation and validation, and clinically meaningful failure modes among other potential factors.
</p>
  <p>
  <strong>Building on last year's workshop on assessment of medical video SI/AI devices, this workshop broadens the scope while maintaining medical video as the central theme. It will focus on three interconnected areas: assessment of SI/AI-enabled medical-video devices, synthetic medical-video data generation and assessment, and application and assessment of foundation models for medical video.</strong>
    Medical video SI/AI may involve evaluation at the frame, lesion, event, procedure, examination, or patient level. Because consecutive frames are highly correlated and clinically important events may occur only briefly, conventional frame-level metrics may provide an incomplete characterization of performance. Assessment approaches that have been explored include temporal localization, detection persistence, detection delay, false-positive and alarm burden, long-duration performance, and clinically meaningful operating endpoints. Applications involving real-time image acquisition support, such as SI/AI-guided ultrasound, may involve additional evaluation of whether AI assistance improves acquisition quality or examination success.
    Datasets that are relevant and representative of the intended use can support reliable model development and assessment. Real-world datasets may vary across patient populations, clinical conditions, imaging systems, operators, institutions, and acquisition environments, while annotation burden and rare-event availability limit dataset development. Assessment of real-world data quality often considers factors such as representativeness, coverage, annotation quality, reference standard validity, and acquisition variability. For synthetic medical video data, additional quality dimensions also warrant consideration, including congruence, coverage, constraint, completeness, compliance, comprehension, and consistency, to determine whether generated data are fit for their intended development or assessment purpose. Synthetic medical video generation pipelines represent a further emerging area for medical video SI/AI development and assessment. These pipelines may leverage diffusion models, generative video foundation models, world models, simulation-based approaches, or hybrid methods to synthesize, augment, or transform medical video with controllable anatomy, pathology, instruments, procedural events, and acquisition conditions. Such capabilities may enable systematic generation of rare or clinically challenging scenarios that may be difficult to capture in real-world datasets. Their utility for downstream applications such as SI/AI training and augmentation, robustness and stress testing, rare-event evaluation, and performance assessment may be additional considerations in evaluation beyond just the quality and clinical plausibility of the generated videos. Open research questions include: (i) how synthetic-video generation pipelines may be characterized, (ii) how well generated data can preserve task-relevant features, and (iii) whether SI/AI systems trained on synthetic video perform comparably on real-world clinical data. These three directions are closely connected: data quality assessment and synthetic generation pipelines support the development and evaluation of medical video SI/AI and foundation models, while performance assessment methods may support evaluation of medical video SI/AI systems in clinically meaningful and reproducible ways. The workshop aims to bring together researchers, clinicians, developers, and regulators to discuss common evaluation approaches, application-specific assessment considerations, and areas for future benchmark and tool development.
  </p>
  <p>
    If you are working on research related to synthetic data, medical video SI/AI, clinical deployment, or evaluation, then: <strong>Evaluation of Medical Video SI/AI: From Acquisition to Performance Assessment and Synthetic Video Generation Pipelines</strong> is the right place for your work!
  </p>
</section>


  <!-- Main directions -->
  <section class="topics">
    <h4 style="color: #2c3e50;">Main direction that will be covered in the workshop:</h4>
    <ul>
      <li><strong>Quality Assessment for Real and Synthetic Medical Video Data</strong>: This direction focuses on the collection, characterization, and quality assessment of real-world and synthetic medical video data. Topics include but are not limited to data representativeness, diversity, and coverage across patient populations, clinical conditions, imaging systems, operators, institutions, and acquisition environments; annotation methodology, reference standards, and data provenance; rare events and clinically challenging scenarios; acquisition variability including lighting, visibility, motion, and image quality; and assessment of whether real-world data are fit for their intended development or assessment purpose. For synthetic medical video data, additional quality considerations include visual and temporal fidelity, clinical plausibility, preservation of clinically and task-relevant features, and consideration of key data-quality dimensions such as congruence, coverage, constraint, completeness, compliance, comprehension, and consistency.
</li>
      <li><strong>Assessment of SI/AI-Enabled Medical Video Devices</strong>: This direction explores study designs and evaluation approaches for benchmarking SI/AI-enabled medical video applications, such as disease and lesion detection, surgical instrument and procedural understanding, and video-based patient monitoring. Topics include but are not limited to representative real-world datasets and reference standards; frame-, lesion-/event-, and patient-level metrics; temporal localization; real-time detection delay; false-positive and alarm burden; detection persistence and consistency; clinically meaningful event definitions and endpoints; lighting, visibility, motion, image-quality, and acquisition variability; validation methodologies; uncertainty and calibration; robustness and distribution-shift testing; generalizability; failure-mode characterization; and consistent or reproducible assessment approaches.</li>
      <li><strong>Synthetic Medical Video Generation Pipelines and Utility Assessment</strong>: This direction focuses on the design, development, validation, and utility assessment of synthetic medical video generation pipelines for SI/AI development and assessment. Topics include but are not limited to text-to-video, image-to-video, video-to-video, simulation-based, and hybrid generation approaches; diffusion models, generative video foundation models, and world models as generative backbones; controllable generation of anatomy, pathology, instruments, procedural events, and acquisition conditions; generation of rare events and clinically challenging scenarios; pipeline validation and comparison of generated outputs against real-world medical video; and utility assessment for downstream applications including data augmentation, robustness and stress testing, rare-event simulation, and SI/AI performance assessment, including whether SI/AI systems trained or evaluated on synthetic video may perform comparably on real-world clinical data, among other considerations.</li>
      
    </ul>
  </section>


<!-- Paper Format & Submission -->
<section class="paper-format">
  <h4 style="color: #2c3e50;">Paper Format &amp; Submission</h4>
  <p>
    Submissions must be anonymized, use the official
    <a href="https://biomedicalimaging.org/2027/papers/"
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
      <li><strong>Relevance:</strong> Alignment with SI/AI evaluation, or deployment challenges in healthcare.</li>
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
    <li><strong>Full paper deadline:</strong>Feb 28, 2027 </li>
    <li><strong>Notification of acceptance:</strong> March 14, 2027 </li>
    <li><strong>Camera-ready deadline:</strong> March 21, 2027 </li>
    <li><strong>Workshop date:</strong> May 25, 2027</li>
    </ul>
  </section>



  <!-- Contact -->
  <section class="contact">
    <h4 style="color: #2c3e50;">Questions?</h4>
    <p>Reach us at <a href="mailto:videoai2027.isbi@gmail.com">videoai2027.isbi@gmail.com</a></p>
  </section>

  <footer style="text-align: center; margin-top: 2em;">
    <p>— Evaluation of Medical Video SI/AI Workshop Team</p>
  </footer>

</div>
