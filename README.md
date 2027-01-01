# Superstore PBIP: project work in Power BI with version control

A project in PBIP format (TMDL + PBIR) that shows what teamwork on a Power BI report in Git looks like: several people, several approaches to analysis, parallel branches, merging, conflicts and report versions.


## 1. Project description and goals

### 1.1 Project description

The project was created as a portfolio exercise. Instead of a single report built entirely by one person, it simulates the work of three analysts on a shared semantic model. Each of them works in their own Git branch and uses a different approach to analysis in Power BI. At the end, their work was merged, and a separate branch was created from the finished version with a view designed for tablet-type mobile devices (Canvas 1000:1600).

The data comes from the sample Superstore dataset (sales, customers, products, regions). The model was built as a star schema with the `FactSales` fact table and the dimensions `DimCustomer`, `DimProduct`, `DimLocation`, `DimRegion`, `DimSegment`, `DimShipMode` and the `Date` calendar.

The project was carried out in Power BI Desktop in PBIP format, and the files were also edited in Visual Studio Code. The model is described in TMDL and the report in PBIR, which makes changes readable in diffs and allows them to be merged.

### 1.2 Main goal

To show that I understand what project work on a Power BI report looks like: the split into model and report, parallel work in branches, conflict resolution and different analytical techniques applied as needed.

### 1.3 Specific goals

1. **Working with Git and PBIP.** Recreate the cycle of branch divergence, merging via pull request, conflict resolution and version tagging.
2. **Three approaches to analysis.** Apply visual calculations, calculation groups and DAX functions where each of them makes sense, and describe the differences.
3. **Multiple versions of one report.** Prepare a desktop version and a version for the mobile view in separate branches.
4. **Documentation of decisions.** Describe the problems encountered along the way and how they were solved.

### 1.4 Adopted rules

- The semantic model is shared by all branches. Each report page belongs to one branch and one "person".
- The `main` branch contains the finished desktop version. Alternative versions live in separate branches and are not merged into `main`.
- Changes to TMDL and JSON files are committed in small steps with descriptive messages.
- Where the result depends on limitations of the data or the platform, this is stated explicitly (sections 2.3 and 5.3).

## 2. Working with Git and problems encountered

### 2.1 Division of work

| Branch | "Person" | Page | Approach |
|---|---|---|---|
| `Customer-Page` | Customer analyst | Customers | visual calculations |
| `Product-Page` | Product analyst | Products | calculation group (`Time Calc`) |
| `main` | merge | all pages | finished version, tag `v1.0-final` |
| `Mobile-View` | mobile view | version for phone or tablet | tag `v1.0-mobile` |


```mermaid
gitGraph
    commit id: "Data model"
    branch Customer-Page
    commit id: "Customers page"
    checkout main
    branch Product-Page
    commit id: "Products page"
    checkout main
    merge Customer-Page
    merge Product-Page
    commit id: "Fix after conflicts" tag: "v1.0-final"
    branch Mobile-View
    commit id: "Mobile view" tag: "v1.0-mobile"
```

The diagram is simplified. The actual history contains additional working branches used to fix the merge, which were deleted once the work was finished.

### 2.2 Problems encountered and decisions

Merging two branches that changed the same files produced conflicts. Files with conflict markers ended up in `main`, which meant Power BI Desktop would not open the project. Fixing this took several iterations.

| No. | File | Problem | Solution |
|---|---|---|---|
| 1 | `report.json` | Both branches changed the theme file name (`customTheme` and `resourcePackages`), conflict markers in a JSON file | Choosing one theme name in both places, consistent with the file in `RegisteredResources` |
| 2 | `pages.json` | Both branches added their page to `pageOrder` | Manual combination: all page identifiers in one list, one `activePageName` |
| 3 | `MeasureFolder.tmdl` | *Accept Both* glued together two versions of the table: duplicated `lineageTag`, measures and `annotation`, so the parser could not see the table partition | Restoring the file from one branch and adding the measures from the other |
| 4 | `model.tmdl` | Duplicated `PBI_ProTooling` annotation | Keeping one annotation with the full list of values |
| 5 | `.tmdl` files | "UTF-8 BOM" error: tools saved the file with a BOM, while Power BI requires UTF-8 without BOM | Saving as UTF-8 without BOM and setting `files.encoding` in VS Code |
| 6 | `model.tmdl` | A Bravo property contained a local path with the Windows user name | Removing the property before making the repository public |
| 7 | `pl-PL.tmdl`, `DAXQueries`, `TMDLScripts` | Files generated by Desktop, where the conflict required no substantive decision | Restoring them from a branch without the conflict |

### 2.3 Lessons from working with PBIP in Git

| Observation | Consequence |
|---|---|
| Pages and visuals sit in separate folders, but the page list (`pages.json`) and the theme (`report.json`) are shared | A conflict almost always concerns the shared files, not the pages themselves |
| Resolving a conflict with *Accept Both* works for appended items, but not for whole TMDL tables | After such a merge, you need to check for duplicated measures, `lineageTag` and annotations |
| Desktop rewrites some files on every save (`pl-PL.tmdl`, `diagramLayout.json`, `activePageName`) | Such changes are worth committing separately as `chore:` |
| Desktop must be closed before switching branches | Otherwise Desktop may overwrite the files swapped in by Git |
| Power BI Desktop has a phone layout, but no separate tablet layout | A tablet version means changing the page size or a separate branch with a phone layout |

## 3. Data model

### 3.1 Model structure

| Table | Role | Description |
|---|---|---|
| `FactSales` | fact table | sales, quantity, discount, profit; relationships with dimensions |
| `DimCustomer` | dimension | customers |
| `DimSegment` | dimension | customer segments (Consumer, Corporate, Home Office) |
| `DimProduct` | dimension | products, categories and subcategories |
| `DimLocation`, `DimRegion` | dimension | locations, states and regions |
| `DimShipMode` | dimension | shipping mode |
| `Date` | dimension | calendar generated with the Bravo tool (SQLBI), marked as a date table |
| `MeasureFolder` | measure table | stores DAX measures |
| `Time Operations` | calculation group | time items (Current, YTD, PY, YoY %) |
| `Customer Sales`, `Displayed Measure`, `Sales Values` | field parameters | Gathering measures in order to create dynamic charts |

### 3.2 Relationships

```mermaid
flowchart LR
    DimCustomer --> FactSales
    DimProduct --> FactSales
    DimLocation --> FactSales
    DimShipMode --> FactSales
    Date --> FactSales
```

| From table | Column | To table | Column | Status |
|---|---|---|---|---|
| `FactSales` | `OrderDate` | `Date` | `Date` | active |
| `FactSales` | `ShipDate` | `Date` | `Date` | inactive (`USERELATIONSHIP`) |

### 3.3 Design decisions

- **Active relationship on order date, inactive on ship date.** As a result, the analysis by default answers the question "when was it sold", while sales by ship date are calculated by a measure with `USERELATIONSHIP`.
- **Calendar from Bravo and a calculation group instead of many time measures.** One group item serves many measures and visuals, so there are no separate `Sales YTD`, `Sales PY` measures, etc.
- **Explicit measures instead of implicit ones.** The model has implicit measures disabled (`discourageImplicitMeasures`), because calculation groups work only on explicit measures.
- **Measures in a single `MeasureFolder` table.** This makes them easier to find and limits conflicts in TMDL files.

### 3.3.1 Key measures

| Measure | Use |
|---|---|
| `Sales Amount`, `Total Quantity`, `Total Discount`, `Total Profit`, `Total Transactions` | base measures |
| `Average Order Value` | average order value |
| `Profit Margin %` | margin as profit divided by sales |
| `Sales PY`, `YoY%` | classic comparison with the previous year (in contrast to the calculation group) |
| `MoM` | month-over-month change |


### 3.4 Model limitations

- Order data ends on 30.12.2017, while ship dates extend to 3.01.2018. The calendar therefore contains a few days of 2018 with no sales, which are excluded with a year filter.
- The calculation group's time items (YTD, PY, YoY %) require a single selected year in the filter context. Without it, the results are misleading.
- The `YoY %` item makes no sense for percentage measures (e.g. `Profit Margin %`), because it gives a percentage of a percentage.

## 4. Report

### 4.1 Customers

Before the merge

<img width="1152" height="725" alt="Strona1" src="https://github.com/user-attachments/assets/7022e9ca-2a2d-40b7-8322-d4914748dc92" />

Finished final version


<img width="1327" height="730" alt="FinishedPage1" src="https://github.com/user-attachments/assets/70e453b2-b94f-4d70-9153-ba31f1a32c15" />
<img width="1372" height="720" alt="FinishedPage1b" src="https://github.com/user-attachments/assets/907970ef-5abd-47ac-85d0-446a85860bd5" />


The customer analyst's page, built in the `Customer-Page` branch.

- **Customer Table** - A table that lets you see customer names and their segment by various measures.
- **Bar Chart** - The chart shows customer segments by various measures
- **Line Chart** - Sales in successive quarters, enriched with a tooltip showing the individual months and MoM%

### 4.2 Products 

Before the merge

<img width="1147" height="728" alt="Strona2" src="https://github.com/user-attachments/assets/468ad8f8-9f5b-4131-bb0e-9c8b6a4f1341" />

Finished final version

<img width="1346" height="718" alt="Finished Page2" src="https://github.com/user-attachments/assets/9e87621e-7459-4488-a211-01ece0a73256" />
<img width="1346" height="722" alt="Finished page2b" src="https://github.com/user-attachments/assets/d2102448-379d-4a6b-bbdc-52e91f7ee135" />


The product analyst's page, built in the `Product-Page` branch.

- **Slicers and Field Parameters** - switch the calculation group items (Current, PY, YoY %) for the KPI cards, Switching between ABC product groups. They are located next to the charts they apply to
- **Line chart** - current year versus previous year, without additional measures but with a category slicer.
- **Bar chart** - which categories are growing (YoY % item with percentage format).
- **"Three views of time" matrix** - categories in rows, calculation group items in columns, multiple measures with a field parameter.



### 4.4 Mobile version 

A separate branch created from the finished version. It shows how a new version is built on existing resources. The visual design was changed while keeping the original palette. The page is a customer search tool intended to support sales staff in conversations with specific customers. The 1600:1000 dimensions serve to keep the existing elements and adapt them to tablet-type devices. 

<img width="443" height="662" alt="MobilePage" src="https://github.com/user-attachments/assets/aabd71e9-3469-4009-93b0-2c58551ec4c4" />


- **Search box and slicers** - Make it possible to identify specific customers 
- **Customer table** - Kept from the desktop version. Customer location data was added to avoid confusing customers who have the same name.
- **KPI** - Show the sales and orders of a given customer.  
- **Product table** - shows the purchases made and their amounts.
- **Column chart** - Makes it possible to determine the preferred delivery method


## 5. Conclusions

### 5.1 Comparison of approaches

| Approach | Where used | Advantages | Limitations |
|---|---|---|---|
| Visual calculations | Customers | quick ad hoc analysis, no changes to the model, no conflicts in TMDL | the logic is tied to a single visual and cannot be reused |
| Calculation group | Products | one definition serves many measures, no multiplication of time measures | requires explicit measures, a selected year and care with percentage measures |

### 5.2 Lessons from teamwork

1. **Splitting by pages limits conflicts but does not eliminate them.** Shared files (`pages.json`, `report.json`, `model.tmdl`) are always a flashpoint.
2. **Model objects are worth adding in separate files.** Conflicts in one large measure table are harder to resolve than in separate files.
3. **After every merge, the project needs to be opened in Desktop.** A green pull request status does not guarantee that the TMDL and JSON files are valid.
4. **Documenting decisions is part of the project.** The description of problems (section 2.2) is as important as the report itself.

### 5.3 Limitations

- The project simulates the work of three people, but all changes are made by one person, so some conflicts were caused deliberately or resulted from a lack of experience with Git.
- The data is sample data and ends in 2017, so the analytical conclusions are for demonstration purposes.
- Power BI Desktop does not offer a separate tablet layout. A tablet version means changing the page size or using a phone layout.
