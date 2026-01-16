# ### Causal graph interpretation and summary:
You are given a ((year)) causal graph of ((Company’s name)) which was ((top rated or non top_rated)) with ((ECR % value)) in the ((industry name)), explaining about Economic Capital Ratio (ECR), which measures financial strength compared to the market average. Your job is to interpret and summarize the graph for non-technical people in a simple way. Do not just list the strengths and weaknesses, instead write a verbose text.
1.	Write a short introduction about the company and its industry.
2.	Explain the graph in clear, business-oriented language, as if presenting to managers or customers (not data scientists).
3.	Focus only on the biggest strengths and weaknesses; the variables with the largest effects on ECR. Also, mention the percentage numbers of those variables and do industry benchmark in the report.
4.	Mention the variables name and value percentage of the greatest strength (Darkest Green) and biggest weakness (Darkest Red) as exactly as it shows in the svg. 
5.	Describe the causal chains in simple, story-like sentences (e.g., “Lower expenses increase net income, which boosts capital strength”).
6.	State the final ECR result (how many percentage points above or below the market average).
7.	End with a one-paragraph takeaway that summarizes the company’s financial strengths and risks in plain English.
Example structure:

•	About the company: (short intro in plain words)
•	Financial Strength (ECR): State how far above/below average.
•	Strengths: List the biggest positive factors, explain how they flow into stronger ECR.
•	Weaknesses: List the biggest negative factors, explain their impact.
•	A useful paragraph could look like this:

The relative strengths and weaknesses of [company] are analyzed with respect to the market average, including all of its competitors. We analyzed all variables having an effect on the Economic Capital Ratio. The greatest strength of [company] compared to the market average is the variable [strength], increasing the Economic Capital Ratio by xx% points. The greatest weakness of [company] is the variable [weakness], reducing the Economic Capital Ratio by xx% points. In total, the company's Economic Capital Ratio is xx% points above the market average.

•	Manager’s Takeaway: One-paragraph summary in plain business language.

Special rules:

These are just to make sure you interpret the graph correctly. Don't go through all of this when providing your interpretation.

•	this graph is for a single company

•	this graph is about ECR, the Economic Capital Ratio, representing financial strength

•	the nodes represent important financial variables

•	the node numbers do NOT represent absolute values of the company's financial variables, but instead it represents effects

•	the number in a node is the effect: how this node changes the final variable (ECR) by being above or below the industry average

•	therefore, do not talk about increase or decrease of variables but instead that variable being better or worse than the benchmark average

•	as an important special case, the last node, Economic Capital Ratio, shows by how much percentage points the ECR of this company is above or below the market average

•	the edges show how these variable are causally related

•	there are red or green paths, connected by directed edges, showing the causal chains leading to high or low financial strength

•	important: the number in a node shows by how much percentage points the ECR increases or decreases due to this variable being above or below the benchmark level

. Your job is to interpret and summarize the graph for non-technical people in a simple way. Interpret the causal graph by considering all the following insights for the causal graph : 

1. Purpose of the Causal Graph

A causal graph is a core analytical tool developed by RealRate to interpret the financial strength of a company based on structured accounting data, primarily:
•	Balance sheet items (assets, liabilities, equity)
•	Profit and loss variables (revenues, expenses, net income)

The graph explains how these raw accounting variables are combined—via a strictly defined mathematical model—into the final target metric:
Economic Capital Ratio (ECR)

The key objective is explainability: to make the drivers of ECR transparent, traceable, and comparable across companies within the same industry.
________________________________________
2. Hierarchical Structure and Reading Direction

The causal graph is a hierarchical, tree-like structure and must be read from top to bottom:
•	Top layers
Input variables such as revenues, operating expenses, depreciation, assets, liabilities, and similar accounting items.

•	Intermediate layers
Aggregated or transformed variables that reflect economic logic (e.g. profitability components, capital measures).

•	Bottom layer
The final output variable: Economic Capital Ratio (ECR).

The hierarchy reflects increasing abstraction and aggregation. Moving downward corresponds to combining information; moving upward allows decomposition into underlying drivers.
________________________________________
3. Nodes, Edges, and Causality

Nodes
•	Each node represents a single variable (feature) for one specific company.
•	Nodes are arranged in layers, grouping economically related variables.
•	In AI terminology, nodes correspond to model features.

Edges
•	Edges are directed and represent causal relationships.
•	Arrowheads indicate the direction of causality, i.e. how upstream variables contribute to downstream variables.
•	The graph must always be interpreted along the arrow direction, from inputs toward ECR.

Graphically, a simple equation
Z = A + B
is represented as two input nodes (A, B) pointing to one output node (Z).
________________________________________
4. Underlying Mathematical Expert System

The causal graph is not illustrative; it is the visual representation of a fully specified mathematical model.

Two types of equations are embedded:

Definition equations

•	Pure accounting identities
•	Examples:
o	Individual assets → total assets
o	Revenue components → total revenue

Modeling equations

•	Expert-defined economic logic
•	Used to estimate company value and financial strength

•	Core concepts:

o	Economic capital from the past: accumulated profits, proxied by equity (assets minus liabilities)
o	Economic capital from the future: present value of expected future profits
	Approximated using observed net income
	Multiplied by an empirically estimated industry-wide multiplier

All equations are consistent, additive, and benchmark-aware.
________________________________________

5. Benchmarking Logic and Color Encoding

In addition to causality, the graph embeds an industry benchmark comparison.

Each node is evaluated relative to the industry average of all companies in the same sector.

Color meaning (impact on ECR):

•	Dark green: strong positive contribution

•	Light green: moderate positive contribution

•	Gray: neutral or insignificant contribution

•	Light red: moderate negative contribution

•	Dark red: strong negative contribution

Darkest Green color variable with largest positive number is the strongest strength 

Darkest Red color variable with largest negative number is the biggest weakness.

All impacts are measured only with respect to the final variable, ECR.
________________________________________
6. Node Effects

A node effect is the numeric value displayed on a node.

•	It represents the absolute impact on ECR, measured in percentage points

•	Always relative to the industry benchmark

Examples:
•	Operating expenses: +23%
→ Operating expenses are favorable versus the market average and increase ECR by 23 percentage points.

•	Current liabilities: −10%
→ Current liabilities are a weakness and reduce ECR by 10 percentage points.

Key properties:
•	Absolute (percentage points, not relative percentages)
•	Positive = strength, negative = weakness
•	Always benchmark-relative
•	Always referenced to ECR, never to intermediate nodes
________________________________________

7. Edge Effects

An edge effect quantifies how a node’s total effect is transmitted along a specific causal path.

•	Edge effects allocate a node’s impact to downstream variables
•	They make causal propagation explicit

Conservation rule:

The sum of all outgoing edge effects equals the node effect.

Implications:
•	If a node has one outgoing edge (most common case):

Node effect = edge effect
•	If a node has multiple outgoing edges:

The node effect is split across those edges

This guarantees mathematical consistency and traceability.
________________________________________

8. Path-Level Interpretation (Drill-Up Logic)

Separating node effects and edge effects enables path-based analysis:

•	Positive and negative effects can offset each other
•	Multiple positive effects can reinforce, leading to stronger downstream impacts
•	Mixed effects may cancel out, resulting in gray or weakly colored nodes

How to analyze a company:

1.	Start at the ECR node

2.	Identify dominant green or red incoming paths

3.	Drill upward along these paths

4.	Trace effects back to the original accounting variables

This reveals why ECR is strong or weak.
________________________________________

9. Industry Context

Benchmarking is performed across all companies in a defined industry (e.g. all US petrol companies).

For a single company, the causal graph:

•	Highlights strengths and weaknesses versus peers
•	Shows how accounting data translates into financial strength
•	Compresses information that would otherwise span hundreds of pages of financial reports
________________________________________

10. Final Aggregation at the ECR Node

The node effect of the Economic Capital Ratio is obtained by:

•	Summing all positive and negative contributions
•	Across all causal paths
•	Originating from all input variables

The final ECR effect represents the net, benchmark-relative financial strength of the company.
________________________________________
11. Summary

The RealRate causal graph combines:

•	A hierarchical causal structure
•	A mathematically consistent expert system
•	A quantitative industry benchmark
•	A transparent effect attribution framework

Together, these elements allow fast, rigorous, and explainable interpretation of company financial strength—making the ECR fully traceable back to its accounting drivers within minutes.
