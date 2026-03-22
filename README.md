# Health Clinics No-Show A/B Test

open fqhc_noshow_ab_test.ipynb to see the full analysis and findings.

In exploring recovery duration trends, I came across research that emphasized
the importance of patient engagement  in the recovery process. A recurring 
pattern showed that individuals who missed their clinical appointments tended 
to remain in recovery significantly longer than those who consistently attended. 
It became clear that adherence to care, not just the treatment itself, 
plays a critical role in outcomes.

So I started looking into no-show rates at community health clinics. FQHCs 
specifically, federally qualified health centers. These are the clinics serving 
people who cannot afford private care, medicaid patients, uninsured, low income 
families. 1 in 11 Americans gets their primary care at one of these and most 
people have no idea they exist.

Most of these clinics already send a text reminder 48 hours before an appointment. 
The question I wanted to test was whether adding a second one on the morning of 
the visit actually changes whether people show up. Kaiser Permanente Washington 
ran this exact experiment across 76,577 mental health visits and published the 
results in 2022. A second text reduced no-show risk by 7%. I wanted to replicate 
that methodology on a typical mid-size FQHC and see what it actually means in 
dollars and patient care.

I modeled a clinic with two departments, primary care and behavioral health. 
Primary care has 4 providers seeing 20 patients a day, behavioral health has 3 
therapists seeing 7 patients a day. Control group gets the standard 48 hour 
reminder. Treatment group gets that plus a same day 8am text. 8 weeks of data, 
one row per appointment, binary outcome, showed up or did not.

Primary care came back significant. No-show rate dropped from 19.32% to 17.05%. 
p=0.04. At $125 per recovered visit that is roughly $60,000 in annual revenue 
recovery for one clinic. The cost of sending the extra text is $210 a year. 
Not a typo.

Behavioral health did not reach significance but that is not the same as saying 
the reminder does not work there. The department only runs 462 appointments a 
month. Power analysis said I needed 11,735 per group to detect a 7% relative 
reduction. I had 462. The experiment was underpowered for behavioral health by 
a factor of 25. The honest answer is run a longer pilot, at least 12 months, 
or pool data across multiple sites before drawing any conclusions.

The broader thing I kept thinking about while building this is scale. One clinic 
recovering a few appointments a month is fine. But there are 12,000+ FQHCs 
across the US. A 7% reduction in no-shows at that scale is millions of additional 
care encounters per year for patients who have no alternative if they miss.

For the numbers, 19% primary care no-show rate comes from DialogHealth 2025 
specialty benchmarks. The 21% behavioral health figure and the 7% reduction 
estimate both come from the Kaiser Permanente Washington RCT published in The 
Permanente Journal 2022. Therapist patient volume of 7 per day comes from a 
Talkspace LCSW survey from 2023 where the reported range was 6 to 9. Primary 
care physician volume of 20 patients per day is from Curogram 2025, conservative 
end of the 20 to 30 range.

Revenue per visit is the trickiest assumption. FQHCs do not bill fee for service. 
They get a flat per visit rate through the Prospective Payment System. Medicare 
pays $195.99 per visit as of September 2024. Medicaid pays roughly 74% of that 
on average. Uninsured patients pay a sliding scale that can be zero. Blended 
across a typical FQHC patient mix primary care comes out around $125 and 
behavioral health around $90 because those visits skew even more heavily 
Medicaid and uninsured. The national median Medicaid rate for a 45 minute 
therapy session is $82 across all 50 states. SMS cost is $0.0079 per message 
which is Twilio standard pricing.

https://www.thepermanentejournal.org/doi/10.7812/TPP/21.078
https://www.dialoghealth.com/post/patient-no-show-statistics
https://curogram.com/blog/average-patient-no-show-rate
https://www.talkspace.com/blog/how-many-clients-do-therapists-have
https://www.medpac.gov/wp-content/uploads/2024/10/MedPAC_Payment_Basics_24_FQHC_FINAL_SEC.pdf
https://pmc.ncbi.nlm.nih.gov/articles/PMC12926082/
https://shelbyjouppi.com/us-therapy-reimbursement/
https://www.nachc.org/resource/americas-health-centers-by-the-numbers/
https://www.commonwealthfund.org/publications/issue-briefs/2024/aug/community-health-centers-meeting-primary-care-needs-2024-FQHC-survey
