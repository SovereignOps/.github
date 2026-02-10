# 🦅 SovereignOps

**Infrastructure as Code for Gulf Sovereignty.**

We build open-source tools to help engineering teams deploy compliant, secure, and sovereign infrastructure in Saudi Arabia (KSA), UAE, and the wider GCC region.

---

## 🛡️ The Mission

Data residency laws (SAMA, NESA, PDPL) are strict. Cloud infrastructure is complex.
SovereignOps bridges the gap with **opinionated, pre-hardened modules** that enforce local compliance by default.

Don't read the 300-page PDF. Use the code.

---

## 📦 Projects

### [terraform-aws-sama](https://github.com/SovereignOps/terraform-aws-sama)
The core infrastructure kit.
- **Support:** AWS, GCP (Dammam), Azure (UAE), OCI (Jeddah).
- **Features:** Private Subnets, CMEK Encryption, Log Retention, Data Residency Checks.
- **Status:** ✅ Production Ready (v1.2.0)

### [policy-gulf-compliance](https://github.com/SovereignOps/policy-gulf-compliance)
The enforcement engine.
- **Tech:** OPA (Open Policy Agent) / Rego.
- **Use Case:** Block non-compliant builds in CI/CD (e.g. "Prevent deployment to `us-east-1`").
- **Status:** ✅ Active

---

## 📜 Compliance Standards
We track the following frameworks:
- 🇸🇦 **SAMA** (Saudi Central Bank) Cyber Security Framework
- 🇸🇦 **PDPL** (Personal Data Protection Law)
- 🇦🇪 **NESA / IAS** (UAE Information Assurance)
- 🇦🇪 **DESC** (Dubai Electronic Security Center)

---

## 🤝 Contribute
We are open source. If you are an engineer in the Gulf, help us build the standard.
[Open an Issue](https://github.com/SovereignOps/terraform-aws-sama/issues)

---
*Maintained by [Reshadat Ali](https://github.com/reshadat)*
