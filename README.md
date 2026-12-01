# AI Crop Doctor

A command-line prototype that matches farmer-selected crop symptoms against a
small set of disease profiles and displays general chemical and non-chemical
management suggestions.

> **Important:** This is an educational, rule-based prototype—not a trained AI
> model, image-recognition system, or reliable plant-disease diagnosis tool.
> A symptom match is only a possibility. Confirm problems with a local
> agricultural extension service before treating crops.

## Supported crops and diseases

- **Tomato:** early blight and late blight
- **Potato:** early blight and late blight
- **Rice:** rice blast and bacterial leaf blight
- **Wheat:** leaf rust

The disease list and symptom profiles are intentionally limited.

## Requirements

- Python 3.10 or later
- No third-party Python packages are required

## Run

Open a terminal in this folder and run:

```powershell
python myfirstproject.py
```

Choose a crop by number, then enter the numbers for the symptoms you observe,
separated by commas. The program ranks diseases by symptom overlap and prints
the number of matched symptoms and the percentage of each disease profile's
listed symptoms that matched, along with management suggestions.

For example:

```text
Crop number: 1
Symptom numbers, separated by commas: 1,3
```

## Treatment and safety

Chemical active ingredients shown by the program are examples only. Approval,
product labels, and permitted crops vary by country and can change. Before using
any pesticide:

1. Confirm the disease with a qualified local agricultural adviser.
2. Check that the product is currently registered for the crop and disease in
   your location.
3. Follow the product label exactly, including protective equipment, application
   instructions, re-entry interval, and pre-harvest interval.
4. Do not use antibiotics or unregistered chemicals as a substitute for
   diagnosis or locally approved advice.

The prototype does not recommend application rates or product brands.

## Project files

- `myfirstproject.py` — interactive crop symptom-matching prototype

## References

These references provide examples of regional crop-management guidance; they
are not a substitute for current local recommendations:

- [UConn Extension: Tomato early blight](https://ipm.cahnr.uconn.edu/tomato-early-blight/)
- [UConn Extension: Tomato late blight](https://ipm.cahnr.uconn.edu/tomato-late-blight/)
- [IRRI Rice Knowledge Bank: Rice blast](http://www.knowledgebank.irri.org/step-by-step-production/growth/pests-and-diseases/diseases/item/blast-leaf-collar)
- [IRRI Rice Knowledge Bank: Bacterial blight](http://knowledgebank.irri.org/decision-tools/rice-doctor/rice-doctor-fact-sheets/item/bacterial-blight/)
- [Montana State University Extension: Wheat fungicide efficacy table](https://www.montana.edu/extension/plantpath/resources/NCERA184Wheatfungicidetable2019.html)
