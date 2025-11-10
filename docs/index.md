# P2P Credit Risk & Lending Simulation Platform  
**Author:** Irina Cursunji  
**Affiliation:** Independent Developer — Financial Engineering Focus  

---

## Abstract  

This project implements a **peer-to-peer (P2P) credit and investment platform prototype**, developed to explore how *quantitative credit-risk models, KYC/AML compliance systems, and investor allocation frameworks* can be integrated into a unified financial-technology environment.  

Built with **Python 3.13**, **Django 4.2**, and **PostgreSQL**, the system demonstrates the architecture of a modern credit intermediation engine:  
- Borrowers submit funding requests,  
- Risk models assign credit scores and expected loss metrics,  
- Investors allocate capital across risk-weighted opportunities.  

The prototype was created as part of Irina Cursunji’s preparation for the **EPFL Master in Financial Engineering** program.  

---

## 1. Project Overview  

The platform simulates a **digital credit intermediation environment**, integrating:  
- **Credit-risk estimation** via borrower and project-level variables,  
- **KYC/AML verification** in line with EU compliance standards,  
- **Investor portfolio allocation** across credit-rated projects,  
- **Administrative dashboards** for liquidity and compliance monitoring.  

The project combines applied programming, financial mathematics, and data-driven risk analytics — demonstrating an understanding of *how financial-engineering principles translate into functional systems*.

---

## 2. Technology Stack  

| Layer | Technology | Purpose |
|-------|-------------|----------|
| Backend | **Python 3.13 + Django 4.2** | Core business logic and ORM |
| Database | **PostgreSQL** | Persistent storage of user, project, and KYC data |
| API | **Django REST Framework** | Exposes REST endpoints |
| Compliance | **django-allauth + MFA** | Secure authentication and identity management |
| Risk Analytics | **NumPy / pandas / matplotlib** | Credit-risk modelling and visualisation |
| Dev Tools | **pytest, ruff, mypy** | Testing, linting, type safety |
| Documentation | **MkDocs + Material Theme** | Developer and academic documentation |

---

## 3. System Architecture  

The platform follows a **modular Django architecture**, where each sub-application represents a financial subsystem.  

### 📁 Project Structure  
#### bridge-capital-master/
##### config/
##### users/                 
Custom user model, authentication logic
##### projects/              
Borrower loan projects
##### credit_risk_analysis/  
 Quantitative credit-risk computation
##### kyc_aml/               
 KYC / AML verification workflows
##### investments/           
Investor allocations & positions
##### locations/             
Country & region metadata
##### frontend_pages/        
Informational and UI templates
##### manage.py              Django entrypoint






### Each sub-app corresponds to a financial subsystem:
#### App	Function
##### users	
Defines borrower and investor entities
##### projects	
Handles loan / funding requests
##### credit_risk_analysis
Core risk engine and PD estimation
#### kyc_aml
Identity verification and compliance
#### investments
Investor allocations and portfolio tracking
## 4. Credit-Risk Engine
The credit_risk_analysis module represents the quantitative core of the system.
It connects borrower and project data to compute probability of default (PD), expected loss (EL), and credit ratings.
### 4.1 Interface Example
score = calculate_credit_risk(user, project)
Inputs:
Borrower data and KYC history
Project parameters (amount, term, geography, purpose)
Verification signals (status, flags)
Outputs:
Continuous risk score between 0–1
Discrete risk rating (A / B / C …)
Probability of default (PD) or expected loss (EL)
### 4.2 Modelling Framework
The system is designed to incorporate multiple quantitative approaches:
Model Type	Method	Description
Logistic / Probit Models	Regression-based PD estimation	Classical credit-risk scoring
Machine Learning Models	XGBoost, LightGBM	Nonlinear pattern detection
Scenario Stress Tests	Monte Carlo or deterministic shocks	Portfolio-level loss sensitivity
Portfolio Metrics	VaR, Expected Shortfall	Aggregated portfolio risk indicators
These components allow flexible research use — from empirical PD calibration to portfolio stress testing.
### 4.3 Credit-Risk Workflow
Project Submission: Borrower submits a new funding request.
Data Aggregation: Risk engine aggregates borrower and project-level features.
Computation: calculate_credit_risk() estimates PD and rating class.
Decision: Project approval depends on credit score thresholds.
Capital Allocation: Approved projects become investable; investors allocate across risk tiers.
This module demonstrates Irina Cursunji’s focus on quantitative model integration within web-based systems, bridging financial theory with applied software engineering.

## 5. KYC / AML Workflow
The kyc_aml app provides configurable identity verification and AML enforcement.
### 5.1 Main Models
#### KycApplication
Stores:
User identity and address proofs
Document metadata (issue / expiry dates)
Compliance status (PENDING, VERIFIED, REJECTED)
Reviewer information and audit timestamps
#### KycSetting
Configures platform-wide compliance parameters:
enable_kyc — global toggle
allow_resubmission — reapplication policy
number_kyc_tries — retry limit
run_check_on_expiry — automatic re-verification
review_frequency — periodic review in days
### 5.2 Academic Relevance
Implements operational risk management controls, reflecting real-world financial regulation and demonstrating awareness of the intersection between quantitative systems and compliance.

## 6. User & Project Models
#### User Model
Extends AbstractUser with custom account_type (Borrower / Investor)
Integrates django-allauth and MFA
Supports enhanced authentication workflows
#### Project Model
Represents borrower’s loan request
Fields: amount, term, use_of_proceeds, country, risk_score
Linked to borrower (ForeignKey)
Approval dependent on credit-risk output


Together, these models form the borrower–investor linkage layer.

## 7. Investments & Capital Allocation
The investments app manages capital allocation and portfolio structure.
### 7.1 Core Models
Investment — individual investor commitments
Portfolio — aggregation of user-level investments
ReturnProfile — performance analytics snapshot
### 7.2 Planned Extensions
Monte Carlo portfolio simulation
Credit-VaR and Expected Shortfall computation
Correlation analysis between project defaults
This layer operationalises risk–return tradeoffs, connecting theoretical portfolio models with real investment data.

## 8. Quantitative & Engineering Methods
Domain	Methodology
Credit Risk	Logistic / Bayesian PD estimation
Portfolio Risk	Variance–Covariance and Monte Carlo simulation
System Design	Django MVC pattern; PostgreSQL normalisation
Compliance	Rule-based KYC document validation
Testing	pytest unit tests and API validation
Demonstrates how financial-engineering methods can be embedded within real systems.

## 9. API & Backend
The system uses Django REST Framework (DRF) for all external interfaces.
### 9.1 Configuration Example
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.TokenAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": (
        "rest_framework.permissions.IsAuthenticated",
    ),
}
### 9.2 Core Endpoints
Endpoint	Description
/api/projects/	Create and list borrower projects
/api/kyc/	Submit and review KYC forms
/api/investments/	Record investor allocations
/api/risk/	Retrieve computed credit-risk results
This modular REST structure enables integration with quantitative notebooks, external datasets, or portfolio simulators.

## 10. Setup & Execution
Local Installation
git clone <repo-url>
cd bridgecapital-master
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements/base.txt
export DATABASE_URL="postgres:///p2p_platform"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
Access:
Application → http://127.0.0.1:8000
Admin Panel → http://127.0.0.1:8000/admin

## 11. Research Applications
This project can be extended to:
Empirical testing of credit-risk models on public datasets,
Portfolio-level stress testing and scenario simulations,
Analysis of KYC-policy effects on portfolio composition,
Educational experiments in financial-system design.
These directions align directly with the EPFL MFE focus on quantitative modelling, computational finance, and systemic risk.

## 12. Example Academic Summary
Project: P2P Credit-Risk & Lending Simulation Platform
Role: Developer / Researcher
Stack: Python 3.13, Django 4.2, PostgreSQL, REST API, MkDocs
Developed a modular prototype integrating credit-risk scoring, borrower KYC verification, and investor allocation logic. Demonstrated the application of probabilistic credit-risk models and compliance workflows in a unified fintech environment — bridging data analytics, software engineering, and financial regulation.

## 13. Acknowledgements
The architectural concept was originally inspired by Bridge Capital, a private-markets intermediary platform.
This academic adaptation was designed and implemented by Irina Cursunji in collaboration with Maxwell Koulen, repurposed for research and educational demonstration in quantitative risk management and fintech systems design.

## 14. References & Further Reading
Basel Committee on Banking Supervision.
Sound Credit Risk Assessment and Valuation for Loans.
Bank for International Settlements (BIS), June 2006.
J. C. Hull.
Risk Management and Financial Institutions.
6th Edition, Wiley & Sons, 2023.
Django Documentation: https://docs.djangoproject.com
End of Documentation – Prepared by Irina Cursunji (2025)
