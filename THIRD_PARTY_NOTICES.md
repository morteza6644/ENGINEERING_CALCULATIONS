# Third-party notices and source attributions

This document records third-party methods, references, and optional dependencies identified during review of the V86 HTML release. It is not a legal opinion and does not replace checking the current terms of the original publishers.

## IAPWS — water and steam property formulations

The application cites and implements/uses calculations or reference values associated with, among other items:

- IAPWS SR1-86(1992), explicit Wagner saturation-pressure relation.
- IAPWS SR6-08(2011), properties of liquid water at 0.1 MPa.
- IAPWS R12-08, viscosity formulation for ordinary water substance.
- IAPWS-IF97 / IAPWS-95 as engineering reference standards in module guidance.

Official source pages:

- https://iapws.org/relguide/Supp-sat.html
- https://iapws.org/technical-guidance/release/LiquidWater
- https://iapws.org/technical-guidance/release/viscosity
- https://iapws.org/documents/release

The V86 file contains a calculated saturation-pressure implementation and a small set of tabulated liquid-water reference points used for interpolation; the UI describes these as calculated/reference data and gives applicable limits. The review did not identify a wholesale copy of an IAPWS steam-table publication embedded as a static table. This is not a claim that every implementation detail has been independently cleared.

IAPWS material located during review states that individual use is permitted with attribution for derivative products, while commercial use requires contacting the relevant IAPWS National Committee or IAPWS. Accordingly:

- Attribute IAPWS wherever these formulations or derived data are used.
- Do not represent IAPWS-derived code/data as being relicensed under a project-wide MIT/BSD/Apache license.
- Do not assume commercial redistribution or commercial use is cleared by this notice. Obtain confirmation from IAPWS/the relevant National Committee before commercial use or before granting downstream commercial rights.
- IAPWS does not endorse this application. The original IAPWS disclaimers and limitations apply to its materials.

Reference for the permission wording located during review: https://iapws.org/public/documents/rN6Li/21-29-NEW.pdf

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
