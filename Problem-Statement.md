## Problem Statement Line

Current retirement planning software lacks transparency and modularity, which prevents users from getting an accurate analysis of their portfolios.

## Description

Currently, most tools related to planning for retirement make generic assumptions that do not represent the user’s best interests. These tools also lack transparency of how they perform analysis and likely are engineered to advertise financial products. While other open-source tools do exist, they are focused on financial auditing and portfolio management without providing methods to model future performance.  This tool allows a user to tune parameters and add functionality to better match their situation and have a completely open view of how the analysis is performed.  

## Success Criteria

- Stable
- Solid Framework “core”
- Extendable by programmers
- Provides Transparent Analysis
- Gives User Agency

## Scope

RetireSimple will be:

- An open-source framework based on data and analysis modules
- Allow for easy creation of module types (i.e. REIT investments, etc.)
- Minimum supported modules: fixed, stocks, bonds, pensions, after-tax investment account, IRA, RIRA, 401k, 403b, 457
- Users can add different types of assets for modelling
- Data Analysis is done on both per-asset and aggregate levels.
- Data analysis allows for user-defined parameters
- Retirement models can account for planned movement of assets as defined by the user
- Produces models based on a monthly time step over an expected lifespan

## Out of Scope

The following is currently considered to be "out of scope" for this project:

- Retirement Planning for other markets (i.e. EU or Asian)
- Formally packaged executable using Electron or similar
- Automatic data collection of investments (such as through APIs)
- Financial advisory features (i.e. suggesting specific investments)
- Financial planning tools (i.e. budgeting, etc.)

Despite these items being out of scope, they may be considered in the future. The open-source focus of this project will also allow for the community to create these features if they are desired.
