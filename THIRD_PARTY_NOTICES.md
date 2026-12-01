# Third-party notices and source attributions

This document records third-party methods, references, and optional dependencies identified during review of the V86 HTML release. It is not a legal opinion and does not replace checking the current terms of the original publishers.

## IAPWS — water and steam property formulations

The application cites and implements/uses calculations or reference values associated with IAPWS releases, including:

- IAPWS SR1-86(1992), saturation properties of ordinary water substance.
- IAPWS SR6-08(2011), properties of liquid water at 0.1 MPa.
- IAPWS R12-08, viscosity formulation for ordinary water substance.
- IAPWS R6-95(2018) / IAPWS-95 and IAPWS-IF97 as engineering reference formulations.

Official source pages and documents:

- SR1-86(1992): https://iapws.org/technical-guidance/release/Supp-sat
- SR6-08(2011): https://iapws.org/technical-guidance/release/LiquidWater
- R12-08: https://iapws.org/technical-guidance/release/viscosity
- IAPWS releases index: https://iapws.org/technical-guidance/release
- IAPWS R6-95(2018): https://iapws.org/public/documents/k3PSK/IAPWS95-2018.pdf

**Permission terms are document-specific.** The cover of IAPWS R6-95(2018) expressly states that publication in whole or in part is allowed in all countries provided attribution is given to IAPWS. The cover of IAPWS SR6-08(2011) contains the same express permission. These statements support reproduction of those particular releases subject to their attribution requirement; they should not automatically be extended to every IAPWS document or product.

A separate IAPWS committee document records a general product notice granting individual use without restriction when attribution is provided for derivative products, and directing users to contact their National Committee/IAPWS about commercial use. This is relevant context but is not a substitute for checking the copyright/permission statement on the exact release used. See https://iapws.org/public/documents/rN6Li/21-29-NEW.pdf.

The V86 file contains a calculated saturation-pressure implementation and a small set of tabulated liquid-water reference points used for interpolation. The review did not identify a wholesale copy of an IAPWS steam-table publication embedded as a static table. This is a technical content review, not a legal opinion or a definitive clearance of every coefficient, data point, or implementation detail.

Required handling for this release:

- Retain explicit attribution to the applicable IAPWS release wherever its formulation or derived data are used.
- Preserve the original release's disclaimer, limitations, and validity range when applicable; do not imply IAPWS endorsement.
- Do not label IAPWS-derived portions as independently relicensed under a project-wide MIT/BSD/Apache license.
- Before claiming unrestricted downstream commercial reuse of the entire application, obtain confirmation for any IAPWS material whose exact release terms do not expressly grant that scope, and separately verify ownership/permissions for all other project content.

Suggested attribution: “Contains calculations based on formulations published by the International Association for the Properties of Water and Steam (IAPWS), including the specific releases cited above. IAPWS does not endorse this software.”

## NIST — standards, unit references, and data references

The application cites NIST publications and resources, including NIST Handbook 44 (2024), the SI units pages, NIST Chemistry WebBook (SRD 69), and REFPROP reference pages. The reviewed HTML contains source citations/links and does not appear to embed a bulk copy of NIST publications or the Chemistry WebBook database.

NIST states that, except for material specifically marked as copyrighted, information on its sites is public information that may be distributed or copied; it also requests appropriate credits. Individual NIST products may have separate terms, and third-party material on NIST pages may remain protected.

Sources:

- https://www.nist.gov/copyrights-disclaimers
- https://www.nist.gov/nist-research-library/library-faqs
- https://doi.org/10.6028/NIST.HB.44-2024
- https://webbook.nist.gov/chemistry/fluid/

Attribution is retained in the application where NIST is cited. Do not imply NIST endorsement.

## CoolProp — optional external engine

The HTML references an optional CoolProp JavaScript/WebAssembly runtime and instructs the user to obtain the runtime separately. The V86 HTML reviewed here does not embed the CoolProp `.js` or `.wasm` binary payloads.

CoolProp is distributed under the MIT License. If CoolProp source, JavaScript, WebAssembly, or other substantial CoolProp components are later copied into this repository or redistributed with the application, include the original copyright and permission notice with those files/distribution.

Sources:

- https://github.com/CoolProp/CoolProp
- https://github.com/CoolProp/CoolProp/blob/master/LICENSE

## Other standards and references

Other standards, publications, manufacturer documents, and engineering references mentioned by the application remain the property of their respective publishers/owners. A citation or link is not a transfer of copyright or a grant to redistribute the source document, tables, figures, or software.

## Project-wide license status

No blanket project-wide open-source license is included in this package because the V86 release contains IAPWS-derived material with distinct terms and the ownership/permission scope for all project contributions has not been independently established in this review. A repository can be made public on GitHub without a license, but absent a license, downstream users do not receive the usual open-source permissions to copy, modify, or redistribute the project.
