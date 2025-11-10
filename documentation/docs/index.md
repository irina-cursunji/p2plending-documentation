# P2P Credit Risk & Lending Simulation Platform  
**Author:** Irina Cursunji  
**Affiliation:** Independent Developer — Financial Engineering Focus  

---

## Abstract  

This project implements a **peer-to-peer (P2P) credit and investment platform prototype**, developed to explore how *quantitative credit-risk models, KYC/AML compliance systems, and investor allocation frameworks* can be integrated into a unified financial-technology environment.  

Built with **Python 3.13**, **Django 4.2**, and **PostgreSQL**, the system demonstrates the architecture of a modern credit intermediation engine:  
- borrowers submit funding requests,  
- risk models assign credit scores and expected loss metrics,  
- investors allocate capital across risk-weighted opportunities.  

The prototype was created as part of Irina Cursunji’s preparation for the **EPFL Master in Financial Engineering**.
---

## 1. Project Overview  

The platform reproduces a simplified P2P credit market, combining:  
- **Credit-risk estimation** using borrower and project-level variables.  
- **KYC/AML verification** workflow compliant with EU standards.  
- **Investor dashboard** for risk-based investment decisions.  
- **Administrative backend** for monitoring credit, liquidity, and compliance data.  

---

## 2. Technology Stack  

| Layer | Technology | Purpose |
|-------|-------------|----------|
| Backend | **Python 3.13 + Django 4.2** | Core logic, ORM, REST API |
| Database | **PostgreSQL** | Persistent storage of users, projects, KYC data |
| API | **Django REST Framework** | Exposes REST endpoints for all entities |
| Compliance | **django-allauth + MFA** | Secure identity, two-factor authentication |
| Risk Analytics | **NumPy / pandas / matplotlib** | Risk scoring and visualization |
| Dev Tools | **pytest, ruff, mypy** | Testing, linting, static typing |
| Docs | **MkDocs + Material Theme** | Developer & academic documentation |

---

## 3. System Architecture  

bridgecapital-master/
├── config/ # Django settings, URLs, WSGI entrypoints
├── users/ # Custom user model, auth logic
├── projects/ # Borrower loan projects
├── credit_risk_analysis/ # Quantitative credit-risk computation
├── kyc_aml/ # KYC/AML verification workflows
├── investments/ # Investor allocations & positions
├── locations/ # Country & region metadata
├── frontend_pages/ # Informational and UI templates
└── manage.py # Django entrypoint

Each app corresponds to a *financial sub-system*:

- **Users** → entities in the financial network (borrowers / investors).  
- **Projects** → funding requests (loan applications).  
- **Credit Risk Analysis** → computes score, category, PD.  
- **KYC / AML** → ensures regulatory compliance.  
- **Investments** → links investor capital to rated projects.

---

## 4. Credit-Risk Engine  

The `credit_risk_analysis` app represents the core quantitative component.  
It implements functions such as:

```python
score = calculate_credit_risk(user, project)
Inputs: borrower data, project parameters, and KYC signals.
Outputs:
continuous risk score (0 – 1),
discrete risk class (A/B/C …),
expected loss or probability of default (PD).
The implementation supports future integration of:
logistic or probit regression models,
gradient boosting / ML methods,
scenario-based expected-loss stress tests.
These methods can be extended with portfolio-level analytics (VaR, Expected Shortfall).
Example flow

Borrower submits a project request.
Engine aggregates borrower + project features.
calculate_credit_risk() produces PD / rating.
Approved projects become investable for users.
This module demonstrates Irina Cursunji’s focus on quantitative model integration in web-based systems, bridging financial theory and applied software engineering.
5. KYC / AML Workflow
The kyc_aml app provides a configurable identity-verification and anti-money-laundering layer.
Main Models
KycApplication
Stores user personal data, IDs, address proofs, and compliance documents.
Tracks kyc_status (PENDING, VERIFIED, REJECTED …).
Records metadata: reviewer, timestamps, IPs.
KycSetting
Global KYC ruleset (singleton):
enable_kyc toggle,
allow_resubmission,
number_kyc_tries,
run_check_on_expiry,
review_frequency, etc.
Academic relevance
Implements operational-risk controls aligned with regulatory finance — an essential topic in quantitative systems design.
6. User & Project Model
User (users/models.py)
Custom AbstractUser extension.
Adds account_type (Borrower / Investor).
Integrates MFA & allauth workflows.
Project (projects/models.py)
Defines loan attributes: amount, term, use_of_proceeds, etc.
Connected to borrower (User FK).
is_approved flag managed via credit-risk results.
Together they form the borrower–investor interaction base.
7. Investments & Capital Allocation
The investments app tracks investor commitments into approved projects.
Models: Investment, Portfolio, ReturnProfile.
Links investor risk tolerance with project risk ratings.
Enables simulation of portfolio metrics: expected return, diversification, default correlation.
Future work: integrate Monte Carlo portfolio simulation and credit-VaR analytics for research use.
8. Quantitative and Engineering Methods
Domain	Methodology
Credit Risk	Logistic / Bayesian probability-of-default estimation
Portfolio Risk	Variance–Covariance and Monte Carlo simulation
System Design	Django MVC pattern, PostgreSQL normalisation
Compliance	Rule-based KYC flags, document validation
Testing	pytest unit tests for model and API integrity
This approach shows practical application of financial-engineering principles in code: turning theoretical models into deployable systems.
9. API & Backend
Implemented with Django REST Framework:
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.TokenAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": ("rest_framework.permissions.IsAuthenticated",),
}
APIs expose:
/api/projects/ — create & list borrower projects
/api/kyc/ — submit & review KYC forms
/api/investments/ — investor allocations
/api/risk/ — retrieve credit-risk results
This modular design allows quantitative experiments with data retrieval and automated decisioning.
10. Setup & Execution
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
Access the platform:
Main app → http://127.0.0.1:8000
Admin → http://127.0.0.1:8000/admin
11. Research Applications
The system can be extended for:
empirical testing of credit-risk models on synthetic or public datasets,
stress testing capital allocations,
simulating effects of regulatory KYC thresholds on portfolio quality,
educational demonstration of financial-system design.
These objectives align with EPFL’s Financial Engineering focus on quantitative modelling, computational finance, and systemic risk.
12. Example Academic Summary (for Portfolio)
Project: P2P Credit-Risk & Lending Simulation Platform
Role: Developer / Researcher
Stack: Python 3.13, Django 4.2, PostgreSQL, REST API, MkDocs
Focus: Integrating credit-risk analytics and KYC / AML compliance within a modular fintech architecture.
Developed a prototype P2P lending system implementing configurable credit-risk scoring, borrower KYC verification, and investor allocation logic. Demonstrated integration of probabilistic models with real-time web frameworks, reflecting applied interests in risk management and computational finance.

13. Acknowledgements
The initial architectural inspiration was drawn from Bridge Capital, a boutique private-markets intermediary platform.
This project represents a re-engineered academic adaptation designed and implemented independently by Irina Cursunji for educational and research purposes in collaboration with Maxwell Koulen.

14. References & Further Reading
Hull, J. C. Risk Management and Financial Institutions. 6th ed., Wiley & Sons, 2023.
Basel Committee on Banking Supervision. Sound Credit Risk Assessment and Valuation for Loans. Bank for International Settlements (BIS), June 2006.  
Django Documentation: https://docs.djangoproject.com/

End of Documentation – Prepared by Irina Cursunji (2025)
