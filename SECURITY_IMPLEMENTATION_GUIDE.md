# Security Implementation Guide - RLS/CLS in Gold Layer

## 📋 Overview

This guide explains how **Row-Level Security (RLS)** and **Column-Level Security (CLS)** are implemented across the Insurance Data AI platform, with special focus on **Gold Layer** integration.

---

## 🏗️ Security Architecture

### **Three-Layer Security Model**

```
┌────────────────────────────────────────────────────────────┐
│                    LAYER 1: BASE TABLES                     │
│         (Created by DLT - NO Security Applied)              │
├────────────────────────────────────────────────────────────┤
│  • customer_dim      - Full PII, unmasked                  │
│  • policy_fact       - All financial data visible          │
│  • claim_fact        - Complete claim details              │
│  • payment_fact      - Full payment information            │
│  • agent_dim         - Complete agent records              │
│                                                            │
│  ⚠️  DIRECT ACCESS BLOCKED via GRANT permissions          │
└────────────────────────────────────────────────────────────┘
                           ↓
┌────────────────────────────────────────────────────────────┐
│               LAYER 2: SECURE VIEWS                         │
│        (With RLS + CLS Applied Dynamically)                 │
├────────────────────────────────────────────────────────────┤
│  • customer_secure   - Row filtered + Column masked        │
│  • policy_secure     - Role-based access control           │
│  • claim_secure      - Fraud data restricted               │
│  • payment_secure    - Financial masking applied           │
│  • agent_secure      - Hierarchy-based filtering           │
│                                                            │
│  ✅ Users access data through these views ONLY            │
└────────────────────────────────────────────────────────────┘
                           ↓
┌────────────────────────────────────────────────────────────┐
│                LAYER 3: GOLD ANALYTICS                      │
│          (Reads from Secure Views)                          │
├────────────────────────────────────────────────────────────┤
│  • Customer 360      - Aggregated customer insights        │
│  • Fraud Detection   - Risk scoring and analysis           │
│  • ML Models         - Predictions and forecasts           │
│  • Dashboards        - Business intelligence               │
│                                                            │
│  ✅ Inherits RLS/CLS from secure views                    │
└────────────────────────────────────────────────────────────┘
```

---

## ✅ IMPLEMENTATION: Gold Layer Files Updated

### **1. Customer 360 Analytics** (`src/gold/build_customer_360.py`)

**✅ FIXED - Now uses secure views:**

```python
# ⭐ BEFORE (Insecure - Direct base table access)
df_customers = spark.table(f"{silver_catalog}.customers.customer_dim")
df_policies = spark.table(f"{silver_catalog}.policies.policy_dim")
df_claims = spark.table(f"{silver_catalog}.claims.claim_fact")

# ⭐ AFTER (Secure - Uses secure views with RLS/CLS)
df_customers = spark.table(f"{silver_catalog}.customers.customer_secure")
df_policies = spark.table(f"{silver_catalog}.policies.policy_secure")
df_claims = spark.table(f"{silver_catalog}.claims.claim_secure")
```

**Security Benefits:**
- ✅ Agents only see their assigned customers
- ✅ Regional managers see only their region
- ✅ SSN, credit scores masked based on role
- ✅ Financial data rounded for analysts

---

### **2. Fraud Detection** (`src/gold/build_fraud_detection.py`)

**✅ FIXED - Now uses secure views:**

```python
# ⭐ BEFORE (Insecure - Direct base table access)
df_claims = spark.table(f"{silver_catalog}.claims.claim_fact")
df_customers = spark.table(f"{silver_catalog}.customers.customer_dim")
df_policies = spark.table(f"{silver_catalog}.policies.policy_dim")

# ⭐ AFTER (Secure - Uses secure views with RLS/CLS)
df_claims = spark.table(f"{silver_catalog}.claims.claim_secure")
df_customers = spark.table(f"{silver_catalog}.customers.customer_secure")
df_policies = spark.table(f"{silver_catalog}.policies.policy_secure")
```

**Security Benefits:**
- ✅ Fraud analysts only see flagged claims
- ✅ Adjusters see only assigned claims
- ✅ Sensitive medical info redacted
- ✅ Fraud scores visible only to authorized roles

---

## 📊 How Security Works at Runtime

### **Example: Agent Querying Customer 360**

```python
# User: agent@company.com (Role: AGENT, Agent ID: AG00123)
df = spark.table("insurance_dev_silver.customers.customer_secure")
df.filter("state_code = 'NY'").show()
```

**Behind the scenes:**

```sql
-- Step 1: Identify current user
CURRENT_USER() → 'agent@company.com'

-- Step 2: Determine role
master_data.get_user_role() → 'AGENT'

-- Step 3: Get agent ID
master_data.get_user_agent_id() → 'AG00123'

-- Step 4: Apply RLS (Row filtering)
WHERE assigned_agent_id = 'AG00123' 
  AND state_code = 'NY'

-- Step 5: Apply CLS (Column masking)
SELECT 
  customer_id,
  full_name,
  master_data.mask_ssn(ssn) AS ssn,        -- Shows 'XXX-XX-1234'
  master_data.mask_email(email) AS email,  -- Shows full email (AGENT has access)
  CASE WHEN role = 'AGENT' THEN NULL       -- Credit score HIDDEN
       ELSE credit_score END AS credit_score

-- Result: Only sees assigned customers with masked PII
```

---

## 🔐 Security Functions Reference

### **Role Detection Functions**

| Function | Purpose | Example |
|----------|---------|---------|
| `master_data.get_user_role()` | Returns current user's role | `'AGENT'`, `'EXECUTIVE'` |
| `master_data.get_user_region()` | Returns user's region | `'NORTHEAST'`, `'WEST'` |
| `master_data.get_user_agent_id()` | Returns user's agent ID | `'AG00123'` |

### **Column Masking Functions**

| Function | Input | Executive | Agent | Analyst |
|----------|-------|-----------|-------|---------|
| `mask_ssn()` | `123-45-6789` | `123-45-6789` | `XXX-XX-6789` | `XXX-XX-XXXX` |
| `mask_email()` | `john@example.com` | `john@example.com` | `john@example.com` | `joh***@example.com` |
| `mask_phone()` | `555-123-4567` | `555-123-4567` | `555-123-4567` | `XXX-XXX-4567` |
| `mask_amount()` | `$45,678` | `$45,678` | `$45,678` | `$46,000` (rounded) |

---

## ⚠️ REMAINING TASKS: Files to Update

### **ML Files** (7 files)

These files currently read from base tables. **Decision needed:**

**Option A: Use Secure Views (Recommended for Production)**
- ✅ Respects user permissions
- ✅ Ensures data governance
- ⚠️ May impact model training if PII masking affects features

**Option B: Keep Base Tables (For Model Training Only)**
- ✅ Complete data for model training
- ⚠️ Requires elevated service account
- ⚠️ Must run in controlled environment

**Files:**
1. `src/ml/predict_fraud_enhanced_sklearn.py`
2. `src/ml/predict_customer_churn_sklearn.py`
3. `src/ml/optimize_premiums_sklearn.py`
4. `src/ml/predict_customer_churn.py`
5. `src/ml/optimize_premiums.py`
6. `src/ml/forecast_claims.py`
7. `src/ml/predict_fraud_enhanced.py`

**Recommended Pattern:**

```python
# Use parameter to switch between secure and base tables
use_secure_views = dbutils.widgets.get("use_secure_views") == "true"

if use_secure_views:
    # For inference/scoring (respects user permissions)
    df_customers = spark.table(f"{silver_catalog}.customers.customer_secure")
else:
    # For model training (requires elevated privileges)
    df_customers = spark.table(f"{silver_catalog}.customers.customer_dim")
    print("⚠️  WARNING: Using base tables - ensure proper authorization!")
```

---

### **Analytics Files** (2 files)

**These MUST use secure views** - they're user-facing reports:

1. ✅ `src/analytics/pipeline_completion_report.py` - **TODO: Update**
2. ✅ `src/analytics/data_quality_validation.py` - **TODO: Update**

---

## 🎯 Best Practices

### ✅ DO:

1. **Always use secure views in user-facing code**
   ```python
   df = spark.table(f"{catalog}.customers.customer_secure")
   ```

2. **Document when base tables are used**
   ```python
   # ⚠️  Using base table for system-level ETL (authorized)
   df = spark.table(f"{catalog}.customers.customer_dim")
   ```

3. **Test with different user roles**
   ```sql
   -- Test as agent
   GRANT SELECT ON VIEW customers.customer_secure TO `agent@company.com`;
   
   -- Verify row count differs by role
   SELECT COUNT(*) FROM customers.customer_secure;
   ```

4. **Add security notes in notebooks**
   ```markdown
   ### ⭐ Security Note
   This notebook uses secure views with RLS/CLS applied.
   Data access is automatically filtered based on your role.
   ```

### ❌ DON'T:

1. **Don't bypass security in Gold layer**
   ```python
   # ❌ BAD - Bypasses security
   df = spark.table(f"{catalog}.customers.customer_dim")
   ```

2. **Don't grant base table access to users**
   ```sql
   -- ❌ BAD - Defeats security purpose
   GRANT SELECT ON TABLE customers.customer_dim TO `users`;
   ```

3. **Don't create derived tables from base tables**
   ```python
   # ❌ BAD - Propagates unsecured data
   base_df = spark.table("customer_dim")
   base_df.write.saveAsTable("customer_summary")  # No security!
   ```

---

## 🔍 Verification Commands

### **Check Current User's Access**

```sql
-- What role am I?
SELECT master_data.get_user_role() AS my_role;

-- How many customers can I see?
SELECT COUNT(*) FROM customers.customer_secure;

-- Compare with total customers (will fail if no access to base table)
SELECT COUNT(*) FROM customers.customer_dim;  -- Permission denied!
```

### **Verify Column Masking**

```sql
-- Check SSN masking
SELECT 
  customer_id,
  ssn_masked  -- See if masked based on your role
FROM customers.customer_secure
LIMIT 5;

-- Check credit score visibility
SELECT 
  customer_id,
  credit_score  -- May be NULL or masked based on role
FROM customers.customer_secure
LIMIT 5;
```

### **Verify Row Filtering**

```sql
-- Agents should only see their customers
SELECT DISTINCT assigned_agent_id 
FROM customers.customer_secure;
-- Should return only your agent_id (or all if EXECUTIVE)
```

---

## 📚 Related Files

- **Security Setup**: `src/setup/03_create_security_rls_cls.sql`
- **RLS Implementation**: `src/security/implement_rls.sql`
- **CLS Implementation**: `src/security/implement_cls.sql`
- **Gold Layer (Fixed)**:
  - ✅ `src/gold/build_customer_360.py`
  - ✅ `src/gold/build_fraud_detection.py`

---

## 🚀 Next Steps

1. ✅ **COMPLETED**: Update Gold layer to use secure views
2. ⏳ **TODO**: Update analytics files to use secure views
3. ⏳ **TODO**: Add use_secure_views parameter to ML files
4. ⏳ **TODO**: Create automated tests for RLS/CLS enforcement
5. ⏳ **TODO**: Add audit logging for sensitive data access

---

## 📞 Support

For questions about security implementation:
- Review: `SECURITY_IMPLEMENTATION_GUIDE.md` (this file)
- Check: Security views in `src/setup/03_create_security_rls_cls.sql`
- Contact: Data Security Team

**Last Updated**: November 2025  
**Status**: Gold Layer Migration Complete ✅

