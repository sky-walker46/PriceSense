<div align="center">

# 📊 PriceSense
### SQL-Powered Pricing Intelligence Framework

Transforming transactional data into revenue-maximizing pricing decisions through elasticity modeling, consumer segmentation, and trend-aware pricing analytics.

![SQL](https://img.shields.io/badge/SQL-Analytics-blue)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-green)
![Pricing Strategy](https://img.shields.io/badge/Pricing-Optimization-orange)
![Data Analytics](https://img.shields.io/badge/Data-Driven-purple)

</div>

---

## 🚀 Overview

PriceSense is an advanced pricing intelligence system designed to eliminate pricing guesswork and replace intuition with data-backed decision making.

The platform analyzes transaction-level sales data, product trend metadata, and consumer personas to uncover:

✅ Price Sensitivity Thresholds  
✅ Demand Elasticity Curves  
✅ Consumer Segment Behavior  
✅ Trend Premium Opportunities  
✅ Regional Pricing Variations  
✅ Revenue vs Volume Trade-offs

The result is a scalable framework that helps brands maximize profitability while maintaining market competitiveness.

---

## 🎯 Business Problem

Modern D2C brands often struggle with:

- Overpricing products and losing demand
- Underpricing products and sacrificing margins
- Understanding consumer willingness-to-pay
- Measuring the impact of product trends on pricing power
- Creating localized pricing strategies

PriceSense addresses these challenges using a structured SQL-driven analytical pipeline.

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │   transactions.csv  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Data Cleaning Layer │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼

┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│ Product Meta   │   │ Consumer Segs  │   │ Pricing Data   │
│ (Trend Layer)  │   │ Persona Layer  │   │ Transactional  │
└───────┬────────┘   └───────┬────────┘   └───────┬────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             ▼

                 ┌──────────────────────────┐
                 │ Pricing Intelligence Hub │
                 └──────────┬───────────────┘
                            │
      ┌─────────────────────┼─────────────────────┐
      ▼                     ▼                     ▼

┌──────────────┐   ┌─────────────────┐   ┌───────────────┐
│ Elasticity   │   │ Trend Premium   │   │ Geo Pricing   │
│ Analysis     │   │ Evaluation      │   │ Optimization  │
└──────────────┘   └─────────────────┘   └───────────────┘

                            ▼

                ┌─────────────────────────┐
                │ Strategic Recommendations│
                └─────────────────────────┘# PriceSense
A Pricing intelligence framework that transforms raw transactional data into actionable pricing decisions
