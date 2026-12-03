---
hidden: true
datacite:
  "@context": "http://schema.org"
  "@type": "Dataset"
  "@id": "https://doi.org/10.23698/aida/handostar"
  name: "Automated diagnosis and classification of hand osteoarthritis"
  about: "Radiology"
  url: "https://datahub.aida.scilifelab.se/10.23698/aida/handostar"
  author:
  - name: "Michael Axenhus"
    "@id": "https://orcid.org/0000-0002-2476-4465"
    "@type": "Person"
  - name: "Anna Wallin"
    #"@id": ""
    "@type": "Person"
  - name: "Jonas Havela"
    #"@id": ""
    "@type": "Person"
  - name: "Sara Severin"
    "@id": "https://orcid.org/0000-0002-3564-2850"
    "@type": "Person"
  - name: "Ablikim Karahan"
    #"@id": ""
    "@type": "Person"
  - name: "Martin Magnéli"
    "@id": "https://orcid.org/0000-0003-0341-0227"
    "@type": "Person"
  - name: "Max Gordon"
    "@id": "https://orcid.org/0000-0002-8080-5815"
    "@type": "Person"
  publisher:
    "@type": "Organization"
    name: "AIDA"
  copyrightYear: 2026
  copyrightHolder:
  - name: "Max Gordon"
    "@id": "https://orcid.org/0000-0002-8080-5815"
    "@type": "Person"
  - name: "Karolinska Institutet"
    url: "https://ki.se/"
    "@type": "Organization"
  provider:
  - name: "Max Gordon"
    email: "max.gordon@ki.se"
    "@id": "https://orcid.org/0000-0002-8080-5815"
    "@type": "Person"
  - name: "AIDA Data Hub"
    email: "aida-data@nbis.se"
    "@id": "https://datahub.aida.scilifelab.se"
    "@type": "Organization"
  dateCreated: "2026-12-02"
  datePublished: "2026-12-02"
  dateModified: "2026-12-02"
  keywords: " AI, hand thumb, Radiology, Xray"
  version: "1.0.0"

  description: |
    Images of hand osteoarthritis that have been anonymized and are suitable for AI implementation and analysis.
  license:
  - name: "Controlled access"
    id: "https://datahub.aida.scilifelab.se/10.23698/aida/handostar#controlled-access"
    "@type": "CreativeWork"
    abstract: |
      Free for use in legal and ethical medical diagnostics research. Please contact the copyright holder to request access.
  - name: "AIDA BY license"
    id: "https://datahub.aida.scilifelab.se/10.23698/aida/handostar#aida-by-license"
    "@type": "CreativeWork"
    abstract: "Free for use within AIDA with attribution."
  citation:
  - "@type": "Article"
    "@id": "https://doi.org/10.1002/jeo2.70639"
    name: |
      Axenhus M, Havela J, Wallin A, Severin S, Karahan A, Gordon M, et al. Deep learning can be used for accurate classification of hand osteoarthritis using plain radiographs. J Exp Orthop. 2026; 13:e70639. https://doi-org.proxy.kib.ki.se/10.1002/jeo2.70639
other:
  shortName: "HANDOSTAR"
  origin: "Clinical"
  status: "Completed"
  annotation: |
    All images were annotated independently by two senior orthopaedic surgeons. In cases of disagreement or non-overlapping classifications, a final label was assigned through consensus discussion. (see original paper for details).

  countries-shared: []
  
  organ:
  - name: "Hand"
    sctid: 85562004 # SNOMED-CT https://termbrowser.nhs.uk/?perspective=full&conceptId1=%s
  age-span: "N/A"
  bytes: 1800000000 # 1.8 GB
  numberOfScans: 27965
  numberOfAnnotations: "N/A"
  resolution: "Native resolution from original radiographs; exported without additional compression (PNG format)"
  modality:
  - "PNG(lossless)"
  scanner: "N/A"
  stain: "N/A"
  phase: "N/A"
  exampleImage:
  - title: "Image of hand osteoarthritis."
    url: "/assets/images/10.23698/aida/handostar/hand.png"
    thumbnail-url: "/assets/images/10.23698/aida/handostar/hand.png"
 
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
