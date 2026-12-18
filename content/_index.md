---
title: Home
date: 2026-08-24
type: landing
seo:
  title: Shenglei Fang — PhD Researcher in AI

sections:
  - block: academic-profile
    id: about
    content:
      author: me
      cv:
        - label: English CV (PDF)
          url: uploads/resume.pdf
          lang: en
        - label: 中文简历 (PDF)
          url: uploads/resume-zh.pdf
          lang: zh-Hans
    design:
      spacing:
        padding: ['3.5rem', '1.25rem', '3.5rem', '1.25rem']

  - block: content-collection
    id: publications
    content:
      title: Selected Publications
      count: 10
      filters:
        folders:
          - publications
      sort_by: Date
      sort_ascending: false
      archive:
        enable: false
    design:
      view: citation
      spacing:
        padding: ['3.5rem', '1.25rem', '3.5rem', '1.25rem']
      background:
        color:
          light: '#f8fafc'
          dark: '#0f172a'

  - block: focus-areas
    id: projects
    content:
      title: Research Projects
      items:
        - name: SLiK
          description: A sequence modelling approach based on learned Sturm–Liouville spectral geometry.
          icon: hero/document-text
          gradient: from-violet-500 to-indigo-500
          url: https://openreview.net/forum?id=xUxa60BiCG
          topics:
            - Accepted at ICLR 2027
            - Spectral Geometry
            - Sequence Modelling

        - name: C2Mamba
          description: A selective state-space model for long sequences that shares continuous-time dynamics across several timescales. Evaluated on whole-slide pathology classification and long-term time-series forecasting.
          icon: hero/arrows-pointing-out
          gradient: from-indigo-500 to-blue-500
          url: publications/c2mamba/
          cta:
            text: Code on GitHub
            url: https://github.com/Fcam34/C2Mamba
          topics:
            - Accepted at AAAI 2027
            - State Space Models
            - Long Sequences

        - name: Vector Bundle Attention (VBA)
          description: A geometry-informed Transformer that represents tokens as base-fiber pairs with learned transport and curvature-aware attention. Evaluated on single-cell and spatial transcriptomics as well as 3D point-cloud classification.
          icon: hero/cube-transparent
          gradient: from-indigo-500 to-violet-500
          url: https://proceedings.mlr.press/v306/fang26q.html
          cta:
            text: Code on GitHub
            url: https://github.com/Fcam34/Vector-Bundle-Attention
          topics:
            - ICML 2026
            - Geometric Attention
            - Transcriptomics

        - name: Dynamic Fractal Mamba
          description: A fractal geometry-inspired multiscale state-space model with shared recursive dynamics across resolutions, designed for robust zero-shot scale generalisation in sequences, spatial omics, and pathology.
          icon: hero/arrows-pointing-out
          gradient: from-blue-500 to-cyan-500
          url: https://proceedings.mlr.press/v306/fang26p.html
          cta:
            text: Code on GitHub
            url: https://github.com/Fcam34/Dynamic-Fractal-Mamba
          topics:
            - ICML 2026
            - State Space Models
            - Scale Invariance

        - name: DeepLUS+ for Fatty Liver Disease
          description: Multimodal deep learning for noninvasive MASH diagnosis using ultrasound and clinical data, validated on multicentre biopsy cohorts and more than 7,000 real-world cases with AUC above 0.96.
          icon: hero/heart
          gradient: from-rose-500 to-orange-500
          topics:
            - Under Review
            - Ultrasound
            - Multimodal Diagnosis

        - name: scSEEK
          description: A self-supervised model trained on 159 million cells for single-cell RNA-seq analysis. It combines a biologically informed mixture of experts, multi-head latent attention, and reinforcement learning to identify cell types and predict responses to perturbations.
          icon: hero/sparkles
          gradient: from-emerald-500 to-teal-500
          topics:
            - Under Review
            - Single-cell RNA-seq
            - Foundation Models

        - name: Hybrid Transformer-Mamba for Medical Imaging
          description: A gated-attention Vision Transformer and Mamba architecture for multimodal disease classification across histopathology, MRI, X-ray, and clinical imaging datasets.
          icon: hero/photo
          gradient: from-fuchsia-500 to-pink-500
          topics:
            - Under Review
            - Medical Imaging
            - Multimodal Learning

        - name: Alzheimer's Disease Prediction
          description: Deep learning models that combine ADNI MRI images and biomarkers, processing 150 GB of imaging data and more than one million clinical data points for disease prediction.
          icon: hero/cpu-chip
          gradient: from-amber-500 to-red-500
          topics:
            - Under Review
            - MRI
            - Biomarkers
    design:
      layout: cards

  - block: academic-history
    id: education
    content:
      title: Education
      author: me
      records: education
    design:
      spacing:
        padding: ['3.5rem', '1.25rem', '3.5rem', '1.25rem']
      background:
        color:
          light: '#f8fafc'
          dark: '#0f172a'

  - block: academic-history
    id: experience
    content:
      title: Work Experience
      author: me
      records: experience
    design:
      spacing:
        padding: ['3.5rem', '1.25rem', '3.5rem', '1.25rem']

  - block: markdown
    id: contact
    content:
      title: Contact
      text: >
        I develop machine learning methods for biology and medicine, with a
        focus on medical imaging, single-cell and spatial transcriptomics,
        and long-sequence modelling. If you work on related questions, I’d be
        happy to exchange ideas or discuss potential collaborations.

        [FangS4@cardiff.ac.uk](mailto:FangS4@cardiff.ac.uk) ·
        [GitHub](https://github.com/Fcam34) ·
        [Google Scholar](https://scholar.google.com/citations?hl=zh-CN&user=_41CUswAAAAJ)
    design:
      spacing:
        padding: ['3.5rem', '1.25rem', '3.5rem', '1.25rem']
      background:
        color:
          light: '#eff6ff'
          dark: '#111827'
---
