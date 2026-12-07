# Orane TalentHire

A simulated recruit-to-hire prototype inspired by SAP SuccessFactors Recruiting.
It uses synthetic data only, was built with AI assistance, and is not SAP software.

## Features
1. Job requisition creation and approval
2. Candidate registration with duplicate e-mail check
3. Pipeline stage management
4. Interview evaluation with a mandatory score before Offer
5. Offer and hire, with automatic requisition closing

Also: dashboard, recruitment funnel report, source effectiveness report and 3 test cases.

## Run on Google Colab
Upload `Orane_TalentHire.ipynb` to Google Colab and choose **Runtime > Run all**.

## Run on your computer
    pip install -r requirements.txt
    python app.py

## Limitations
No login or roles, no SAP, e-mail or calendar integration, and data resets on reload.
