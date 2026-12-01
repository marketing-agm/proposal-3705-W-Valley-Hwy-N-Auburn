# 3705 W Valley Hwy N: content status

## Outstanding

1. **Confirm the fees.** The fee structure is carried over from the 838 Seneca proposal: $750 a month
   until lease commencement, then 3% of gross rents with a $1,500 monthly minimum, plus $1,500 one-time
   onboarding. At $70,000 a month, 3% is $2,100. The figures appear on the cover letter, the contents
   line, the Fees page and the Fees rail.
2. **Management agreement.** There is no Auburn agreement PDF. The "Request the Agreement" button on
   slide 09 opens an email to Cindy Miller. Swap in a PDF download once a draft exists (see README).
3. **Check the lease figures against the lease as signed.** Everything on the Property, 90 Days,
   Operations, Strategy and Fees pages comes from the tenant's draft lease (v1) and the October 2026
   LOI. See `docs/INFORMATION-REQUEST.md` for the points that should be settled first.

The proposal carries no `class="tbd"` placeholders and no `.tbd-note` boxes. The CSS for both is left
in `index.html` so a future placeholder can reuse it.

## PDF

`AGM-3705-W-Valley-Hwy-N-Management-Proposal.pdf` is built by `node scripts/build-pdf.js` and has to be
rebuilt after any change to the proposal. The deck and the PDF are separate files and will drift otherwise.

## Release check

- Rebuild the PDF
- `grep -c 'class="tbd"' index.html` returns 0
- `grep -c 'class="tbd-note"' index.html` returns 0
- No em dashes in any file. Use `python3 -c "print(open('index.html',encoding='utf-8').read().count(chr(0x2014)))"`

## How this proposal differs from 838 Seneca (2026-12-01)

Same sections, layout and voice. Tailored content:

- Cover and Property: four buildings, 48,350 SF on 5.59 acres, M-1, the brochure aerial, King County
  Assessor parcel data, and a Tenancy block built from the Papé draft lease.
- Responsibility Under the Lease now states the draft lease's actual split instead of a recommended one,
  and adds drainage and the storm water vault and pond, utility lines, tax forwarding and compliance with law.
- Environmental: fueling station, oil/water separator, storm water vault and pond, wetland, and the
  lease's pre-2027 baseline.
- First 90 Days runs through lease commencement (January 1, 2027) and rent commencement (March 1, 2027).
  The second track is Papé's onboarding and initial improvements.
- Operations: the interim cell covers the Landlord's Work before delivery, the emergency cell explains
  the lease's two-day self-help clause, and a Tenant Alterations cell was added under Capital Projects.
- Strategy: Hold or Sell (with Papé's ROFO), Renewal and Rent Growth, and Brokers (JLL, Lee & Associates).
- Track Record: the same Pacific Business Park case study and comparable assets, noting Pacific is a
  short drive south.
- Agreement: the agreement button requests the agreement by email.
