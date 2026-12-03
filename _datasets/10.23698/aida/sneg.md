---
hidden: true
datacite:
  "@context": "http://schema.org"
  "@type": "Dataset"
  "@id": "https://doi.org/10.23698/aida/sneg"
  name: "Stroke Neglect: Synthetic Image and Video Dataset for Spatial Neglect Assessment After Stroke"
  about: "Synthetic visual data"
  url: "https://datahub.aida.scilifelab.se/10.23698/aida/sneg"
  author:
  - name: "Hoor Jalo"
    #"@id": ""
    "@type": "Person"
  - name: "Lotte Sophie Assinck"
    #"@id": ""
    "@type": "Person"
  - name: "Diego Alejandro Vergara Duque"
    #"@id": ""
    "@type": "Person"
  - name: "Stefan Candefjord"
    #"@id": ""
    "@type": "Person"
  publisher:
    "@type": "Organization"
    name: "AIDA"
  copyrightYear: 2026
  copyrightHolder:
  - name: "Chalmers University of Technology"
    url: "https://www.chalmers.se"
    "@type": "Organization"
  - name: "Hoor Jalo"
    #"@id": ""
    "@type": "Person"
  - name: "Lotte Sophie Assinck"
    #"@id": ""
    "@type": "Person"
  - name: "Diego Alejandro Vergara Duque"
    #"@id": ""
    "@type": "Person"
  - name: "Stefan Candefjord"
    #"@id": ""
    "@type": "Person"
  provider:
  - name: "Stefan Candefjord"
    #"@id": ""
    #email: ""
    "@type": "Person"
  - name: "AIDA Data Hub"
    email: "aida-data@nbis.se"
    "@id": "https://datahub.aida.scilifelab.se"
    "@type": "Organization"
  dateCreated: "2026-12-03"
  datePublished: "2026-12-03"
  dateModified: "2026-12-03"
  keywords: " Stroke, neglect, synthetic data, gaze, computer vision."
  version: "1.0.0"

  description: |
    This dataset contains synthetic still images and synthetic videos designed to support research on automated assessment of spatial neglect after stroke. The         examples represent three intended classes: left-sided neglect, right-sided neglect and no neglect.
    The still images represent variations in head orientation and gaze direction. The videos simulate a bedside visual assessment in which hand movements are presented on the left, on the right or on both sides. The moving hand is highlighted in green to make the stimulus visible. The simulations capture selected head and gaze behaviours relevant to visual inattention and extinction in item 11 of the NIHSS (National Institute of Health Stroke Scale).
    The 3D faces were reconstructed using the FLAME facial model and source photographs from Flickr-Faces-HQ (FFHQ). Blender was used to render the still images and create the hand models. Unity and custom C# scripts were used to animate the gaze and hand stimuli and generate the videos.
  license:
  - name: "Controlled access"
    id: "https://datahub.aida.scilifelab.se/10.23698/aida/sneg#controlled-access"
    "@type": "CreativeWork"
    abstract: |
      Free for use in research or education.
  - name: "AIDA BY license"
    id: "https://datahub.aida.scilifelab.se/10.23698/aida/sneg#aida-by-license"
    "@type": "CreativeWork"
    abstract: "Free for use within AIDA with attribution."
  citation:
  - "@type": "Article"
    "@id": "https://doi.org/10.1145/3130800.3130813"
    name: |
      FLAME: Li T, Bolkart T, Black MJ, Li H, Romero J. Learning a model of facial shape and expression from 4D scans. ACM Transactions on Graphics. 2017;36(6):Article 194. https://doi.org/10.1145/3130800.3130813
  - "@type": "Repository"
    "@id": "https://github.com/NVlabs/ffhq-dataset"
    name: |
      FFHQ: Karras T, Laine S, Aila T. Flickr-Faces-HQ Dataset (FFHQ) [dataset]. NVIDIA Research; 2019. Available from: https://github.com/NVlabs/ffhq-dataset
other:
  shortName: "SNEG"
  origin: "Clinical"
  status: "Dataset generated. Clinical validation ongoing."
  annotation: |
    Each image and video was assigned an item-level label based on the scenario it was generated to represent. Four neurologists from Sahlgrenska University Hospital (Gothenburg, Sweden) were involved in the clinical verification. The review was designed so that two neurologists independently assess each item. Reviewers chose left-sided neglect, right-sided neglect, no neglect or “Can’t say” when the example provided insufficient information for a confident classification. Disagreements were solved through consensus discussion.
  countries-shared: []
  
  organ: []
  age-span: "N/A"
  bytes: 3000000000 # 3 GB
  numberOfScans: "N/A"
  numberOfAnnotations: "N/A"
  resolution: "PNG images: 1920 × 1080 pixels (Full HD). MP4 videos: 3840 × 2160 pixels (4K UHD)"
  modality:
  - "Rendered still images and simulated assessment videos."
  scanner: "N/A"
  stain: "N/A"
  phase: "N/A"
  exampleImage:
  - title: "Synthetic still images representing the three intended classes. (Left) Left-sided neglect, (Middle) no neglect and (Right) Right-sided neglect. Left and right refer to the virtual patient’s perspective"
    url: "/assets/images/10.23698/aida/sneg/sneg1.png"
    thumbnail-url: "/assets/images/10.23698/aida/sneg/sneg1.png"
  - title: "Example frame from the simulated hand-movement assessment. The moving hand is highlighted in green to identify the active visual stimulus."
    url: "/assets/images/10.23698/aida/sneg/sneg2.png"
    thumbnail-url: "/assets/images/10.23698/aida/sneg/sneg2.png"
 
---

## License
### Controlled access
Free for use in legal and ethical medical diagnostics research.

{% include data-access-requirements.md %}

{% include rems-link.md %}

### AIDA BY license
Copyright
{{ page.datacite.copyrightYear }}
{{ page.datacite.copyrightHolder | map: "name" |  join: ", " }}

Permission to use, copy, modify, and/or distribute this data within Analytic
Imaging Diagnostics Arena ([AIDA](https://medtech4health.se/aida)) for the
purpose of medical diagnostics research with or without fee is hereby granted,
provided that the above copyright notice and this permission notice appear in
all copies, and that publications resulting from the use of this data cite the
following works:

{{ page.datacite.author | map: "name" | array_to_sentence_string }}
({{ page.datacite.datePublished | date: "%Y" }})
{{ page.datacite.name }}
[doi:{{ doi }}]({{ page.datacite["@id"] }}).
{% for c in page.datacite.citation %}

  [{{ c.name }}]({{c["@id"]}})
{% endfor %}

THE DATA IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD
TO THIS DATA INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN
NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR
CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA
OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS
ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR CHARACTERISTICS OF THIS
DATA.
