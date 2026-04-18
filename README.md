# Account Aggregator SDK — India's Account Aggregator Framework Implementation

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/badge/TypeScript-5.x-blue" alt="TypeScript">
    <img src="https://img.shields.io/badge/Sahamati-FIP-FIU-green" alt="Sahamati">
    <img src="https://img.shields.io/badge/RBI-Regulated-orange" alt="RBI">
    <img src="https://img.shields.io/badge/AA-Framework-blue" alt="Account Aggregator">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>Complete Account Aggregator (AA) Framework SDK for India</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier Financial Technology Company</p>
    <p>TypeScript • FIP Integration • FIU Services • Sahamati Certified • RBI Compliant • Data Portability</p>
  </p>
</div>

---

## 🚀 Overview

**Account Aggregator SDK** is a comprehensive implementation of India's **Account Aggregator (AA) framework** — a decentralized data portability system that enables users to securely share their financial information across institutions. This SDK provides everything you need to build FIPs (Financial Information Providers), FIUs (Financial Information Users), and AA-consented applications.

The Account Aggregator framework, regulated by RBI and governed by Sahamati (the AA ecosystem authority), enables **consent-driven data sharing** between banks, NBFCs, insurance companies, and other financial institutions. This SDK makes it easy to integrate with this transformative system.

### Why Account Aggregator SDK?

- **RBI Regulated** — Fully compliant with Account Aggregator guidelines
- **Sahamati Compatible** — Certified for the Sahamati AA ecosystem
- **Bank Coverage** — Support for major Indian banks and FIPs
- **Consent-First Design** — User consent at the core of all operations
- **FIP & FIU Ready** — Build both provider and consumer applications
- **Secure Data Handling** — AES-256 encryption with FIDO authentication

---

## 🔗 What is Account Aggregator?

The **Account Aggregator (AA)** framework is India's answer to secure financial data sharing. It allows individuals to voluntarily share their financial data (from banks, mutual funds, insurance, pension funds, etc.) with regulated entities through a network of Account Aggregators.

### How It Works

```
┌─────────┐    Consent    ┌─────────────┐    Data Request    ┌─────────┐
│  User   │◄────────────►│  Account    │◄─────────────────►│   FIP   │
│         │               │ Aggregator  │                    │ (Bank)  │
└─────────┘               └─────────────┘                    └─────────┘
                               ▲
                               │ Data Flow
                               ▼
                          ┌─────────┐
                          │   FIU   │
                          │ (App)   │
                          └─────────┘
```

- **FIP (Financial Information Provider):** Banks, NBFCs, insurers who hold user financial data
- **FIU (Financial Information User):** Apps/services that want to access user data
- **AA (Account Aggregator):** Intermediary facilitating secure data flow

---

## 🎯 Key Features

### FIP (Financial Information Provider) Integration

```typescript
import { AccountAggregator, FIPClient, FIUClient } from '@codexxa/account-aggregator-sdk';

// Initialize as FIP (data provider for banks)
const fipClient = new FIPClient({
  mode: 'fip',
  institutionId: 'SBIN-FIP-001', // State Bank ID
  fipType: 'bank', // 'bank' | 'nbfc' | 'insurance' | 'pension' | 'mutual-fund'
  apiVersion: 'v2',
  encryptionKey: process.env.FIP_ENCRYPTION_KEY
});

// Register FIP with AA
await fipClient.registerFIP({
  name: 'State Bank of India',
  identifier: 'SBIN-FIP-001',
  types: ['accounts', 'transactions', 'balances', 'loans'],
  baseUrl: 'https://api.sbi.co.in/aa',
  publicKey: fipPublicKey,
  signingCertificate: fipSigningCert
});

console.log('FIP Registered with AA:', fipClient.fipId);

// Handle data request from FIU
fipClient.onDataRequest(async (request) => {
  console.log('FIU Request:', request.fiuId);
  console.log('Consent ID:', request.consentId);
  console.log('Data Types:', request.dataTypes);
  
  // Fetch user's financial data (with user authorization)
  const userData = await fipClient.fetchUserData({
    userId: request.userId,
    consentId: request.consentId,
    dataTypes: request.dataTypes,
    dateRange: {
      from: request.fromDate,
      to: request.toDate
    }
  });
  
  // Encrypt and send back to AA
  return fipClient.encryptAndSign(userData);
});
```

### FIU (Financial Information User) Integration

```typescript
// Initialize as FIU (data consumer - your app)
const fiuClient = new FIUClient({
  mode: 'fiu',
  institutionId: 'MYAPP-FIU-001',
  fiuType: 'lending-app', // 'lending-app' | 'wealth-management' | 'insurance' | 'tax-filing'
  apiVersion: 'v2',
  consentConfig: {
    purpose: 'loan-origination',
    frequency: 'one-time',
    dataRetention: 30 // days
  }
});

// Register FIU with AA
await fiuClient.registerFIU({
  name: 'My Lending App',
  identifier: 'MYAPP-FIU-001',
  licenseType: 'NBFC', // Your regulatory license
  operations: ['lending', 'kyc'],
  baseUrl: 'https://api.mylendingapp.com/aa',
  publicKey: fiuPublicKey
});

// Create consent request
const consentRequest = await fiuClient.createConsent({
  userId: 'user-12345',
  userName: 'Rajesh Kumar',
  userPhone: '+919876543210',
  purpose: 'personal-loan-assessment',
  description: 'To assess your eligibility for a personal loan of up to ₹5 lakhs',
  dataTypes: [
    'accounts.basic',
    'transactions.summary',
    'balances.current',
    'loans.outstanding',
    'loans.emis'
  ],
  frequency: 'one-time',
  expiry: '2024-12-31T23:59:59Z',
  permissions: {
    creditScore: true,
    incomeVerification: true,
    expenseAnalysis: true
  }
});

console.log('Consent ID:', consentRequest.consentId);
console.log('Consent URL:', consentRequest.consentUrl);

// Handle consent approval callback
fiuClient.onConsentApproved(async (event) => {
  console.log('User approved consent');
  console.log('Consent ID:', event.consentId);
  
  // Request data from AA
  const dataRequest = await fiuClient.requestData({
    consentId: event.consentId,
    sessionId: event.sessionId
  });
  
  // Receive data from FIP via AA
  const financialData = await fiuClient.fetchData(dataRequest.sessionId);
  
  console.log('Account Balance:', financialData.accounts[0].balance);
  console.log('Monthly Income:', financialData.income.monthly);
  console.log('Outstanding Loans:', financialData.loans.total);
  
  // Use data for lending decision
  const loanEligible = await assessLoanEligibility(financialData);
});
```

### Supported Financial Data Types

| Data Type | Description | FIPs |
|-----------|-------------|------|
| **Accounts** | Savings, current, FD, RD accounts | Banks |
| **Transactions** | Credit/debit history, UPI, NEFT | Banks |
| **Balances** | Current balance, available credit | Banks, NBFCs |
| **Loans** | Personal, home, auto, credit card | Banks, NBFCs |
| **Insurance** | Life, health, motor policies | Insurers |
| **Mutual Funds** | Holdings, NAV, transactions | AMCs |
| **Pension** | NPS, EPF, pension corpus | EPFO, NPS |
| **Tax** | Form 16, ITR history | GSTN |

---

## 🏦 Real-World Use Cases

### Use Case 1: Digital Lending Platform

```typescript
// Lending app using AA for instant loan processing
import { AccountAggregator, CreditEngine, LoanProcessor } from '@codexxa/account-aggregator-sdk';

class InstantLoanApp {
  constructor() {
    this.aa = new FIUClient({
      institutionId: 'INSTALOAN-FIU-001',
      fiuType: 'digital-lending'
    });
  }

  async applyForLoan(userId: string, loanAmount: number) {
    // Step 1: Request user consent
    const consent = await this.aa.createConsent({
      userId,
      purpose: 'personal-loan-assessment',
      dataTypes: [
        'accounts.basic',
        'transactions.summary-12months',
        'balances.current',
        'loans.outstanding',
        'loans.emis'
      ],
      expiry: '2024-12-31T23:59:59Z'
    });

    // Wait for user consent (via app/WebView)
    const consentApproved = await this.waitForConsent(consent.consentId);
    
    if (!consentApproved) {
      throw new Error('User declined consent');
    }

    // Step 2: Fetch financial data
    const financialData = await this.aa.fetchFinancialData({
      consentId: consent.consentId,
      includeRiskAssessment: true
    });

    // Step 3: Analyze income
    const incomeAnalysis = CreditEngine.analyzeIncome({
      monthlySalary: financialData.income.monthly,
      otherIncome: financialData.income.other,
      incomeStability: financialData.income.stability,
      employerType: financialData.employment.type
    });

    // Step 4: Calculate existing obligations
    const obligations = CreditEngine.calculateObligations({
      existingLoans: financialData.loans,
      creditCardUtilization: financialData.creditCards.utilization,
      recurringEMIs: financialData.emis.total
    });

    // Step 5: Assess creditworthiness
    const assessment = CreditEngine.score({
      incomeScore: incomeAnalysis.score,
      obligationRatio: obligations.debtToIncomeRatio,
      transactionBehavior: financialData.transactions.analysis,
      accountQuality: financialData.accounts.qualityScore,
      historyLength: financialData.creditHistory.years
    });

    // Step 6: Calculate loan eligibility
    const eligibility = LoanProcessor.calculateEligibility({
      requestedAmount: loanAmount,
      incomeScore: incomeAnalysis.score,
      debtToIncomeRatio: obligations.debtToIncomeRatio,
      creditScore: assessment.creditScore,
      existingObligations: obligations.totalMonthly
    });

    return {
      eligible: eligibility.isEligible,
      maxAmount: eligibility.maxAmount,
      interestRate: eligibility.interestRate,
      tenure: eligibility.recommendedTenure,
      processingTime: 'instant',
      approvalProbability: eligibility.approvalProbability
    };
  }

  private waitForConsent(consentId: string): Promise<boolean> {
    // Implement WebView/modal flow for consent
    return new Promise((resolve) => {
      // Listen for consent callback
      this.aa.onConsentResult(consentId, (result) => {
        resolve(result.status === 'APPROVED');
      });
    });
  }
}
```

### Use Case 2: Wealth Management App

```typescript
// Investment advisor using AA for comprehensive financial picture
const wealthApp = new FIUClient({
  institutionId: 'WEALTHWISE-FIU-001',
  fiuType: 'wealth-management'
});

async function generateInvestmentRecommendation(userId: string) {
  // Request comprehensive financial data
  const consent = await wealthApp.createConsent({
    userId,
    purpose: 'investment-advisory',
    dataTypes: [
      'accounts.all',
      'investments.mutual-funds',
      'investments.stocks',
      'investments.bonds',
      'insurance.life',
      'insurance.health',
      'pension.nps',
      'pension.epf',
      'loans.all',
      'real-estate.owned'
    ],
    duration: '12-months' // Annual consent for ongoing advisory
  });

  // Get all financial data
  const completePicture = await wealthApp.fetchCompleteFinancialData({
    consentId: consent.consentId,
    includeAggregations: true,
    includeAnalysis: true
  });

  // Aggregate all assets
  const assetSummary = {
    bankBalance: completePicture.accounts.totalBalance,
    investments: {
      mutualFunds: completePicture.investments.mutualFunds.totalValue,
      stocks: completePicture.investments.stocks.totalValue,
      bonds: completePicture.investments.bonds.totalValue
    },
    insurance: {
      lifeCover: completePicture.insurance.life.sumAssured,
      healthCover: completePicture.insurance.health.sumAssured
    },
    retirement: {
      nps: completePicture.pension.nps.corpus,
      epf: completePicture.pension.epf.balance
    },
    liabilities: {
      homeLoan: completePicture.loans.home?.outstanding || 0,
      personalLoan: completePicture.loans.personal?.outstanding || 0,
      carLoan: completePicture.loans.auto?.outstanding || 0
    }
  };

  // Calculate net worth
  const totalAssets = Object.values(assetSummary.investments).reduce((a, b) => a + b) + 
                      assetSummary.bankBalance + assetSummary.retirement.nps + assetSummary.retirement.epf;
  const totalLiabilities = Object.values(assetSummary.liabilities).reduce((a, b) => a + b);
  const netWorth = totalAssets - totalLiabilities;

  // Generate recommendations
  return generatePortfolioRecommendation({
    netWorth,
    monthlyIncome: completePicture.income.monthly,
    monthlyExpenses: completePicture.expenses.average,
    existingInvestments: assetSummary.investments,
    age: completePicture.demographics.age,
    riskProfile: completePicture.riskProfile,
    taxBracket: completePicture.tax.bracket
  });
}
```

### Use Case 3: Insurance Underwriting

```typescript
// Insurance company using AA for faster underwriting
const insuranceAA = new FIUClient({
  institutionId: 'PROTECTINSURE-FIU-001',
  fiuType: 'insurance-underwriting'
});

async function underwriteLifeInsurance(userId: string, sumAssured: number) {
  const consent = await insuranceAA.createConsent({
    userId,
    purpose: 'insurance-underwriting',
    dataTypes: [
      'accounts.basic',
      'income.monthly',
      'loans.outstanding',
      'expenses.monthly',
      'existing-insurance.policies'
    ]
  });

  const financialProfile = await insuranceAA.fetchFinancialData({
    consentId: consent.consentId,
    includeIncomeVerification: true
  });

  // Underwriting analysis
  const underwriting = {
    incomeMultiple: sumAssured / (financialProfile.income.monthly * 12),
    loanCoverage: financialProfile.loans.total / sumAssured,
    existingCover: financialProfile.insurance.totalSumAssured / sumAssured,
    expenseRatio: financialProfile.expenses.monthly / financialProfile.income.monthly
  };

  // Risk scoring
  let riskScore = 100;
  if (underwriting.incomeMultiple > 10) riskScore -= 20;
  if (underwriting.loanCoverage > 0.3) riskScore -= 15;
  if (underwriting.expenseRatio > 0.7) riskScore -= 10;

  return {
    approved: riskScore >= 60,
    riskClass: riskScore >= 80 ? 'standard' : riskScore >= 60 ? 'substandard' : 'declined',
    premiumLoading: riskScore >= 80 ? 0 : (80 - riskScore) * 0.5,
    additionalChecks: riskScore < 80 ? ['medical-exam', 'income-verify'] : []
  };
}
```

---

## 🏛️ Sahamati Integration

### AA Ecosystem Participation

```typescript
import { SahamatiRegistry, AANetwork } from '@codexxa/account-aggregator-sdk';

// Get list of approved AAs
const aaRegistry = new SahamatiRegistry({
  environment: 'production' // 'sandbox' | 'production'
});

const approvedAAs = await aaRegistry.getActiveAAs();
console.log('Available Account Aggregators:', approvedAAs.length);

// AA capabilities
for (const aa of approvedAAs) {
  console.log(`AA: ${aa.name}`);
  console.log(`  License: ${aa.licenseType}`);
  console.log(`  FIPs Connected: ${aa.fipCount}`);
  console.log(`  Data Types: ${aa.supportedDataTypes.join(', ')}`);
}

/* Sample output:
Available Account Aggregators: 5
AA: Setu AA
  License: RBI Licensed
  FIPs Connected: 140
  Data Types: accounts, transactions, balances, loans, insurance, investments

AA: CAMS AA
  License: RBI Licensed
  FIPs Connected: 120
  Data Types: accounts, mutual-funds, insurance, pension

...
*/
```

### Direct AA Connection

```typescript
// Connect to specific AA
const aaConnection = new AANetwork({
  aaId: 'setu-aa', // Choose your AA partner
  environment: 'production',
  credentials: {
    clientId: process.env.AA_CLIENT_ID,
    clientSecret: process.env.AA_CLIENT_SECRET
  }
});

// Session management
const session = await aaConnection.createSession({
  userId: 'user-12345',
  deviceBinding: 'device-fingerprint-hash',
  consentId: 'consent-abc123'
});

// Handle callbacks
session.onDataReceived((data) => {
  // Process financial data
  console.log('Data received from:', data.fipName);
  console.log('Accounts:', data.accounts.length);
});

// Refresh token management
session.onTokenExpiring((token) => {
  return aaConnection.refreshToken(token);
});
```

---

## 🔐 Security & Privacy

### Consent Management

```typescript
import { ConsentManager, PrivacyControls } from '@codexxa/account-aggregator-sdk';

// Create consent with fine-grained controls
const consent = new ConsentManager({
  version: '2.0',
  auditEnabled: true
});

// Define consent scope
const consentScope = consent.createScope({
  dataTypes: ['accounts', 'transactions', 'balances'],
  timeBound: {
    from: '2024-01-01',
    to: '2024-03-31'
  },
  purpose: {
    primary: 'loan-assessment',
    additional: ['fraud-prevention', 'regulatory-reporting']
  },
  restrictions: {
    maxUses: 3,
    shareWithThirdParty: false,
    derivativeDataUse: false
  }
});

// User consent verification
const verifiedConsent = await consent.verifyAndLock({
  userId: 'user-12345',
  consentScope,
  verificationMethod: 'aadhaar-econsent', // 'aadhaar-econsent' | 'netbanking' | 'mobile-banking'
  authMode: 'otp'
});

console.log('Consent Hash:', verifiedConsent.consentHash);
console.log('Audit Trail ID:', verifiedConsent.auditId);
```

### Privacy Controls

```typescript
// Privacy-first configuration
const privacy = new PrivacyControls({
  mode: 'strict',
  dataHandling: {
    storageDuration: 30, // days
    encryptionAtRest: true,
    encryptionInTransit: true,
    accessLogging: true
  },
  userRights: {
    dataPortability: true,
    rightToDelete: true,
    rightToRectify: true,
    rightToObject: true
  }
});

// Handle data deletion requests (GDPR, DPDPA compliant)
await privacy.handleDeletionRequest({
  userId: 'user-12345',
  requestType: 'full-deletion',
  scope: 'all-consented-data',
  reason: 'user-requested'
});

console.log('All user data deleted');
console.log('Deletion audit trail:', privacy.getAuditTrail());
```

---

## 📊 Financial Data Analysis

### Built-in Analytics

```typescript
import { FinancialAnalyzer, IncomeVerification, ExpenseCategorization } from '@codexxa/account-aggregator-sdk';

const analyzer = new FinancialAnalyzer();

// Analyze transaction patterns
const transactionAnalysis = analyzer.analyzeTransactions({
  transactions: userTransactions,
  period: '12months',
  categories: {
    income: ['salary', 'freelance', 'investment-returns', 'refunds'],
    expenses: ['rent', 'utilities', 'groceries', 'entertainment', 'shopping', 'travel']
  }
});

console.log('Monthly Average Income:', transactionAnalysis.income.average);
console.log('Monthly Average Expenses:', transactionAnalysis.expenses.average);
console.log('Savings Rate:', transactionAnalysis.savingsRate, '%');
console.log('Cash Flow Pattern:', transactionAnalysis.trend); // 'stable' | 'increasing' | 'decreasing'

// Income verification
const incomeVerification = IncomeVerification.verify({
  declaredIncome: 100000, // ₹1 lakh per month
  actualBankCredits: transactionAnalysis.income.total / 12,
  salaryCredits: transactionAnalysis.income.salary,
  additionalIncome: transactionAnalysis.income.other
});

console.log('Income Match:', incomeVerification.matchPercentage, '%');
console.log('Verification Status:', incomeVerification.status);
// 'verified' | 'minor-variance' | 'significant-variance' | 'unverifiable'
```

### Credit Score Integration

```typescript
// Connect with CIBIL, Experian for complete credit picture
import { CreditBureau, CreditReportGenerator } from '@codexxa/account-aggregator-sdk';

const creditBureau = new CreditBureau({
  bureau: 'cibil', // 'cibil' | 'experian' | 'equifax' | 'crif'
  apiKey: process.env.CREDIT_BUREAU_KEY
});

// Get credit report
const creditReport = await creditBureau.getReport({
  userId: 'user-12345',
  consentId: 'consent-abc123',
  reportType: 'full' // 'summary' | 'full' | 'score-only'
});

// Combine with AA data for comprehensive assessment
const combinedAssessment = CreditReportGenerator.comprehensive({
  aaData: financialData,
  creditReport: creditReport,
  accountHistory: completePicture.accounts
});

console.log('CIBIL Score:', combinedAssessment.cibilScore);
console.log('Total Credit Exposure:', combinedAssessment.totalCreditExposure);
console.log('Credit Utilization:', combinedAssessment.creditUtilization, '%');
console.log('Payment History:', combinedAssessment.paymentHistoryScore);
```

---

## 🛠️ Quick Start

### Installation

```bash
npm install @codexxa/account-aggregator-sdk
# or
yarn add @codexxa/account-aggregator-sdk
```

### Initialize as FIU (Your App)

```typescript
import { AccountAggregator } from '@codexxa/account-aggregator-sdk';

// Initialize
const aa = new AccountAggregator({
  mode: 'fiu',
  environment: 'production', // 'sandbox' | 'production'
  institutionId: 'YOUR-APP-FIU-ID',
  aaPartner: 'setu', // Choose AA partner
  encryptionKey: process.env.AA_ENCRYPTION_KEY
});

// Register user
await aa.registerUser({
  userId: 'user-12345',
  phone: '+919876543210',
  email: 'user@example.com'
});

// Create consent request
const consent = await aa.createConsentRequest({
  userId: 'user-12345',
  purpose: 'loan-assessment',
  dataTypes: ['accounts', 'transactions', 'balances', 'loans']
});

// Redirect user to consent approval
redirectToConsentPortal(consent.consentUrl);

// Handle callback
aa.handleConsentCallback(callbackData, (financialData) => {
  console.log('Received financial data:', financialData);
  // Use for your business logic
});
```

---

## 📋 SDK API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `AccountAggregator` | Main SDK for AA framework integration |
| `FIPClient` | Financial Information Provider implementation |
| `FIUClient` | Financial Information User implementation |
| `ConsentManager` | Consent creation, verification, management |
| `SahamatiRegistry` | AA ecosystem discovery and registration |
| `AANetwork` | Direct connection to specific AA |
| `FinancialAnalyzer` | Transaction and income analysis |
| `CreditBureau` | Credit score integration |
| `PrivacyControls` | Data privacy and GDPR/DPDPA compliance |

### Supported AAs

| AA Name | Status | FIP Coverage | Specialties |
|---------|--------|--------------|-------------|
| Setu AA | Active | 140+ FIPs | Banks, NBFCs, Insurance |
| CAMS AA | Active | 120+ FIPs | Mutual Funds, Insurance |
| FinArk AA | Active | 80+ FIPs | Banks, NBFCs |
| Cookiejar AA | Active | 60+ FIPs | Banks |
| Yodlee | Active | 150+ FIPs | Global banks |

---

## 🌏 Supported FIPs (Banks & Institutions)

### Banks

- State Bank of India, HDFC Bank, ICICI Bank, Axis Bank, Kotak Mahindra
- Punjab National Bank, Bank of Baroda, Canara Bank, Union Bank
- IDFC First, RBL Bank, Yes Bank, IndusInd Bank

### NBFCs

- Bajaj Finserv, Tata Capital, Bajaj Finance, HDB Financial
- L&T Finance, Muthoot Finance, Shivalik Bank

### Insurance

- LIC, HDFC Life, ICICI Prudential, SBI Life, Bajaj Allianz

### Investment Platforms

- Zerodha, Groww, Angel One, Paytm Money (Mutual Funds)

---

## 📚 Related SDKs from Codexxa

| SDK | Description |
|-----|-------------|
| **[FintechKit SDK](https://github.com/Codexxa-Business-Solution/fintechkit-sdk)** | React Native fintech with UPI, Aadhaar eKYC |
| **[DocuBot SDK](https://github.com/Codexxa-Business-Solution/docubot-sdk)** | RAG chatbot for financial document analysis |
| **[FraudShield SDK](https://github.com/Codexxa-Business-Solution/fraudshield-sdk)** | ML-based fraud detection for financial transactions |
| **[SpeakEasy SDK](https://github.com/Codexxa-Business-Solution/speakeasy-sdk)** | Voice AI for customer onboarding |
| **[Hyperledger Fabric SDK](https://github.com/Codexxa-Business-Solution/hyperledger-fabric-sdk)** | Enterprise blockchain for financial services |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **Account Aggregator Integration** — FIP/FIU development and AA ecosystem onboarding
- **Digital Lending Platforms** — End-to-end loan origination with AA integration
- **RBI Compliance** — SEBI, RBI, IRDAI compliant financial applications
- **Consent Management Systems** — GDPR/DPDPA compliant data handling
- **Financial Data Analytics** — Credit scoring, risk assessment, income verification

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Financial Solutions:** [codexxa.in/fintech](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in)

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>