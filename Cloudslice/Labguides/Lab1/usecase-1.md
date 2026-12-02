# Use Case 1: Build a retail operations data agent with Microsoft Fabric IQ

**Estimated duration:** 75 minutes

**Introduction**

The **Ontology (preview)** item in **Microsoft Fabric IQ** is a business-centric semantic layer. In an ontology, you define **entity types** (such as stores, products, and shipments), their **properties**, the **relationships** between them, and business **rules**, and then bind them to data in OneLake. People and AI agents can then ask questions in natural language without knowing the underlying tables or joins.

**Scenario**

**Zava** is a fictional multi-region retailer that sells general merchandise, perishable goods, and frozen products, such as ice cream and frozen pizza, through its network of stores. Regional distribution centers ship products to the stores, and every store has refrigeration units that keep frozen products at a safe temperature.

Frozen products are Zava’s highest-risk category. When a store’s freezer runs too warm, or a popular product runs out, Zava loses sales and has to throw stock away. The data that the store operations team needs to spot these problems is spread across several systems:

- **Store, product, inventory, and shipment data** in a lakehouse

- **Real-time telemetry** from the refrigeration units (temperature, humidity, and door status) in an eventhouse

Every week, the operations team needs to answer this question:

*Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.*

Today, an analyst answers it by joining tables by hand, and each team has its own definition of terms such as *high-priority store*, *low on-shelf availability*, and *cold-chain exception*.

In this lab, you are a data engineer at Zava. You build an ontology named **RetailSalesOntology** in **Microsoft Fabric IQ** that describes Zava’s stores, products, inventory, shipments, and refrigeration units in business terms, with shared definitions and rules. You then use the **Ontology agent** to answer the question in natural language. Finally, you create the **Zava Ops Agent**, a Fabric data agent that gives the operations team the same answers.

**Objectives**

In this lab, you will:

- Prepare a lakehouse and an eventhouse as data sources

- Create an ontology with entity types, including an inherited entity type, and bind them to data

- Create relationship types, add metadata and business rules, and save a version

- Explore the ontology and materialize a graph to run a path query

- Ask questions with the **Ontology agent**

- Create, test, and publish a **Fabric data agent** that uses the ontology

**Solution architecture**

The solution has four layers. The **data layer** in OneLake holds Zava’s lakehouse tables and refrigeration telemetry. The **semantic layer** in Fabric IQ describes that data in business terms with the ontology, and a graph model is materialized from it. In the **agent layer**, the Ontology agent and the Zava Ops Agent use the ontology as context. In the **consumption layer**, data engineers build the ontology, and the operations team asks questions in Fabric and other Microsoft tools.

![](./media/image1.png)

**Detailed architecture**

The following diagram shows the components that you create in each exercise of this lab.

![](./media/image2.png)

**Prerequisites**

- A Fabric workspace on an F2 or higher capacity

- Ontology (preview), Copilot, and Fabric data agent tenant settings enabled by your Fabric administrator

- The lab files in **C:\LabFiles\Lab1**

**Note:** Ontology, the Ontology agent, and ontology sources in the Fabric data agent are in **preview**. If your screen shows slightly different labels, the order of the steps is the same. AI-generated answers can vary between runs.

## Exercise 1: Set up the environment

In this exercise, you prepare the two data sources for the ontology: a lakehouse with five tables of static business data, and an eventhouse with streaming refrigeration telemetry.

### Task 1: Create a workspace

1.  Open your browser, go to +++https://app.fabric.microsoft.com/+++, and sign in with the following credentials:

|              |                                                  |
|--------------|--------------------------------------------------|
| **Username** | +++@lab.CloudPortalCredential(User1).Username+++ |
| **Password** | +++@lab.CloudPortalCredential(User1).Password+++ |

2.  On the **Welcome to Fabric** page, select **+ New workspace**.

    ![](./media/image3.png)

3.  In the **Create a workspace** pane, enter +++Fabric IQ Ontology@lab.LabInstance.Id+++ in the **Name** field.

4.  Expand **Advanced**. Under **License mode**, select **Fabric**, and then select **Apply**.

    ![](./media/image4.png)

    **Note:** Wait until the workspace opens. This can take up to a minute.

### Task 2: Create a lakehouse and load five tables

1.  In the workspace, select **+ New item**. In the **New item** pane, search for +++Lakehouse+++, and then select **Lakehouse**.

2.  In the **New Lakehouse** dialog, enter +++IQ_Lakehouse+++ in the **Name** field, clear the **Lakehouse schemas** checkbox, and then select **Create**.

    ![](./media/image5.png)

3.  The lakehouse opens on the **Get data in your lakehouse** page.

    ![](./media/image6.png)

4.  Select the **Upload files** tile.

    ![](./media/image7.png)

5.  In the **Upload files** pane, select the **folder** icon to browse for files.

    ![](./media/image8.png)

6.  In the **Open** dialog, go to **C:\LabFiles\Lab1**. Hold down **Ctrl** and select these five files: **dim_refrigeration_units**, **dimlocations**, **dimproducts**, **fact_inventory_positions**, and **factshipments**. Select **Open**.

    ![](./media/image9.png)

    **Important:** Don’t select **refrigeration_telemetry**. You load that file into the eventhouse in Task 3.

7.  In the **Upload files** pane, verify that the five file names are listed, and then select **Upload**.

    ![](./media/image10.png)

8.  Under **Current uploads**, wait until all five files show a green check mark, and then close the **Upload files** pane by selecting **X**.

    ![](./media/image11.png)

9.  In the **Explorer** pane, select the **Files** folder. Verify that the five CSV files are listed.

    ![](./media/image12.png)

10. Hover over **dimlocations.csv**, select the **…** (More options) icon, and then select **Load to Tables** \> **New table**.

    ![](./media/image13.png)

11. In the **Load file to new table** dialog, keep the table name **dimlocations** and the default settings, and then select **Load**.

    ![](./media/image14.png)

12. Wait until **dimlocations** appears under **Tables** in the **Explorer** pane.

    ![](./media/image15.png)

13. Repeat steps 10 to 12 for **dimproducts.csv**: select **…** \> **Load to Tables** \> **New table**, and then select **Load**.

    ![](./media/image16.png)

    ![](./media/image17.png)

14. Repeat the same steps for **fact_inventory_positions.csv**.

    ![](./media/image18.png)

    ![](./media/image19.png)

15. Repeat the same steps for **factshipments.csv**.

    ![](./media/image20.png)

    ![](./media/image21.png)

16. Repeat the same steps for **dim_refrigeration_units.csv**.

    ![](./media/image22.png)

    ![](./media/image23.png)

17. Expand **Tables** in the **Explorer** pane, and verify that it contains five tables: **dim_refrigeration_units**, **dimlocations**, **dimproducts**, **fact_inventory_positions**, and **factshipments**.

    ![](./media/image24.png)

    **Note:** If you encounter Fabric capacity issues during the lab, pause the Fabric capacity in the Azure portal for about 5 minutes, and then resume it.

### Task 3: Load the telemetry into an eventhouse

1.  In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>**.

    ![](./media/image25.png)

2.  Select **+ New item**. In the **New item** pane, search for +++Eventhouse+++, and then select **Eventhouse**.

    ![](./media/image26.png)

3.  In the **New Eventhouse** dialog, enter +++TelemetryDataEH+++ in the **Eventhouse name** field, and then select **Create**.

    ![](./media/image27.png)

    **Note:** Fabric automatically creates a KQL database with the same name as the eventhouse.

4.  When the eventhouse opens, select the **TelemetryDataEH** KQL database under **KQL databases**. On the ribbon, select **Get data** \> **Local file**.

    ![](./media/image28.png)

5.  In the **Get data** window, under **Select or create a destination table**, select **+ New table**. Enter +++RefrigerationTelemetry+++ as the table name, and then select the **check mark**.

    ![](./media/image29.png)

6.  Under **Add up to 1,000 files**, select **Browse for files**.

    ![](./media/image30.png)

7.  In the **Open** dialog, go to **C:\LabFiles\Lab1**, select **refrigeration_telemetry**, and then select **Open**.

    ![](./media/image31.png)

8.  Verify that **refrigeration_telemetry.csv** is listed with a green check mark, and then select **Next**.

    ![](./media/image32.png)

9.  On the **Inspect the data** page, review the columns (**TelemetryId**, **UnitId**, **Timestamp**, **TemperatureC**, and more), and then select **Finish**.

    ![](./media/image33.png)

10. On the **Summary** page, wait until the status shows **1 blobs: 1 succeeded, 0 failed**, and then select **Close**.

    ![](./media/image34.png)

11. Under **KQL databases** \> **TelemetryDataEH** \> **Tables**, verify that the **RefrigerationTelemetry** table is listed and that the **Data Activity Tracker** shows the ingested rows.

    ![](./media/image35.png)

12. In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>** to return to it.

    ![](./media/image36.png)

**Checkpoint:** Your workspace contains **IQ_Lakehouse** (five tables) and **TelemetryDataEH** (one table).

## Exercise 2: Build the ontology

An **entity type** is a business concept, such as a store. Its **properties** come from the columns of a bound table. A child entity type **inherits** all the properties of its parent. In this exercise, you create the ontology and seven entity types.

### Task 1: Create the ontology

1.  In the workspace, select **+ New item**. In the **New item** pane, search for +++Ontology+++, and then select **Ontology (preview)**.

    ![](./media/image37.png)

2.  In the **New Ontology** dialog, enter +++RetailSalesOntology+++ in the **Name** field, and then select **Create**.

    ![](./media/image38.png)

    **Tip:** Ontology names can contain only letters, numbers, and underscores.

3.  The ontology opens on an empty **Get started** page. In this lab, you build the ontology step by step from the ribbon.

    ![](./media/image39.png)

### Task 2: Create and bind the Store entity type

1.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image40.png)

2.  In the **Add entity type** dialog, enter +++Store+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image41.png)

3.  The **Store** entity type appears on the canvas. Select the **…** (More options) icon on the **Store** entity type, and then select **Bind data**.

    ![](./media/image42.png)

4.  On the **Bind data** page, select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image43.png)

5.  In the **OneLake catalog** window, expand **IQ_Lakehouse**, select the **dimlocations** table, and then select **Select**.

    ![](./media/image44.png)

6.  The **dimlocations** table is added as the **Primary** data source. In the left pane, select **Properties**.

    ![](./media/image45.png)

7.  On the **Bind data: Properties** page, review the properties that are created from the table columns (**LocationId**, **LocationType**, **Name**, **Region**, **City**, **PriorityTier**, and more).

    ![](./media/image46.png)

8.  Select **Create**.

    ![](./media/image47.png)

9.  The **Configure** page of **Store** opens and shows the bound properties and their data source.

    ![](./media/image48.png)

10. In the breadcrumb at the top of the page, select **Home** to return to the ontology canvas.

    ![](./media/image49.png)

### Task 3: Create the other six entity types

Create the remaining entity types with the same steps as in Task 2. Use this table as a reference:

| Entity type             | Inherits from | Table to bind                                                |
|-------------------------|---------------|--------------------------------------------------------------|
| Product                 |               | IQ_Lakehouse \> dimproducts                                  |
| Frozen Product          | **Product**   | IQ_Lakehouse \> dimproducts                                  |
| Inventory               |               | IQ_Lakehouse \> fact_inventory_positions                     |
| Shipment                |               | IQ_Lakehouse \> factshipments                                |
| Refrigeration Unit      |               | IQ_Lakehouse \> dim_refrigeration_units                      |
| Refrigeration Telemetry |               | TelemetryDataEH \> TelemetryDataEH \> RefrigerationTelemetry |

**Create the Product entity type**

1.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image50.png)

2.  Enter +++Product+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image51.png)

3.  On the **Product** entity type, select **…** \> **Bind data**.

    ![](./media/image52.png)

4.  Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image53.png)

5.  Expand **IQ_Lakehouse**, select **dimproducts**, and then select **Select**.

    ![](./media/image54.png)

6.  In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image55.png)

7.  In the breadcrumb, select **Home**.

    ![](./media/image56.png)

**Create the Frozen Product entity type (inherits from Product)**

8.  On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image57.png)

9.  Enter +++Frozen Product+++ in the **Entity type name** field. Expand **Additional configuration**, and under **Choose entity to inherit from (optional)**, select **Product**. Keep **Default** under **Choose namespace (optional)**, and then select **Add**.

    ![](./media/image58.png)

    **Important:** Don’t skip the inheritance setting. If you select **Add** without choosing **Product**, Frozen Product isn’t linked to Product. You check this link in Exercise 5.

10. On the **Frozen Product** entity type, select **…** \> **Bind data**.

    ![](./media/image59.png)

11. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image60.png)

12. Expand **IQ_Lakehouse**, select **dimproducts**, and then select **Select**.

    ![](./media/image61.png)

13. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image62.png)

14. In the breadcrumb, select **Home**.

    ![](./media/image63.png)

**Create the Inventory entity type**

15. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image64.png)

16. Enter +++Inventory+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image65.png)

17. On the **Inventory** entity type, select **…** \> **Bind data**.

    ![](./media/image66.png)

18. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image67.png)

19. Expand **IQ_Lakehouse**, select **fact_inventory_positions**, and then select **Select**.

    ![](./media/image68.png)

20. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image69.png)

21. In the breadcrumb, select **Home**.

    ![](./media/image70.png)

**Create the Shipment entity type**

22. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image71.png)

23. Enter +++Shipment+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image72.png)

24. On the **Shipment** entity type, select **…** \> **Bind data**.

    ![](./media/image73.png)

25. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image74.png)

26. Expand **IQ_Lakehouse**, select **factshipments**, and then select **Select**.

    ![](./media/image75.png)

27. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image76.png)

28. In the breadcrumb, select **Home**.

    ![](./media/image77.png)

**Create the Refrigeration Unit entity type**

29. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image78.png)

30. Enter +++Refrigeration Unit+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image79.png)

31. On the **Refrigeration Unit** entity type, select **…** \> **Bind data**.

    ![](./media/image80.png)

32. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image81.png)

33. Expand **IQ_Lakehouse**, select **dim_refrigeration_units**, and then select **Select**.

    ![](./media/image82.png)

34. In the left pane, select **Properties**, and then select **Create**.

    ![](./media/image83.png)

**Create the Refrigeration Telemetry entity type (eventhouse)**

35. In the breadcrumb, select **Home**. On the **Home** ribbon, select **+ Add entity type**.

    ![](./media/image84.png)

36. Enter +++Refrigeration Telemetry+++ in the **Entity type name** field, and then select **Add**.

    ![](./media/image85.png)

37. On the **Refrigeration Telemetry** entity type, select **…** \> **Bind data**.

    ![](./media/image86.png)

38. Select **Add** next to **Data sources**, and then select **OneLake catalog**.

    ![](./media/image87.png)

39. Expand the eventhouse **TelemetryDataEH**, then the KQL database **TelemetryDataEH**, select the **RefrigerationTelemetry** table, and then select **Select**.

    ![](./media/image88.png)

    **Note:** This entity type uses streaming data from the eventhouse, not a lakehouse table.

40. In the left pane, select **Properties**. Review the properties (**TelemetryId**, **UnitId**, **Timestamp**, **TemperatureC**, **HumidityPct**, **DoorOpen**, and **SensorStatus**), and then select **Create**.

    ![](./media/image89.png)

41. In the breadcrumb, select **Home**.

    ![](./media/image90.png)

**Checkpoint:** The **Explorer** pane lists seven entity types under **Entity Types**: **Store**, **Product**, **Frozen Product**, **Inventory**, **Shipment**, **Refrigeration Unit**, and **Refrigeration Telemetry**.

## Exercise 3: Create relationship types

A **relationship type** links an origin entity type to a target entity type. For each relationship, you choose one property on each side, and the two properties must hold the same values.

### Task 1: Create the operates relationship

1.  In the **Explorer** pane, select **Store**. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image91.png)

2.  In the **Add new relationship** dialog, enter the following details, and then select **Add**:

    - **Name**: +++operates+++

    - **Origin entity type**: **Store**

    - **Target entity type**: **Refrigeration Unit**

    ![](./media/image92.png)

3.  The **operates** relationship appears on the canvas as a line between **Store** and **Refrigeration Unit**.

    ![](./media/image93.png)

4.  On the canvas, select the **operates** label on the line to open the relationship details.

    ![](./media/image94.png)

5.  Under **Origin entity type**, in **Property**, select **LocationId**. Under **Target entity type**, in **Property**, select **StoreId**. Select **Save**.

    ![](./media/image95.png)

    **Note:** This means that the **LocationId** of a store matches the **StoreId** of a refrigeration unit.

6.  When **Successfully updated the relationship type** appears, select **Cancel** to close the relationship details.

    ![](./media/image96.png)

7.  In the breadcrumb, select **Home**.

    ![](./media/image97.png)

### Task 2: Create the other five relationship types

Create the remaining relationship types with the same steps as in Task 1. Use this table as a reference:

| Relationship name         | Origin entity type (property) | Target entity type (property)    |
|---------------------------|-------------------------------|----------------------------------|
| +++stockedAt+++           | Inventory (StoreId)           | Store (LocationId)               |
| +++stockedAtProduct+++    | Product (ProductId)           | Inventory (ProductId)            |
| +++deliversTo+++          | Shipment (ToStoreId)          | Store (LocationId)               |
| +++contains+++            | Shipment (ProductId)          | Product (ProductId)              |
| +++hasTelemetryReading+++ | Refrigeration Unit (UnitId)   | Refrigeration Telemetry (UnitId) |

**Create stockedAt (Inventory to Store)**

1.  On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image98.png)

2.  Enter +++stockedAt+++ as the **Name**, select **Inventory** as the **Origin entity type** and **Store** as the **Target entity type**, and then select **Add**.

    ![](./media/image99.png)

3.  On the canvas, select the **stockedAt** label.

    ![](./media/image100.png)

4.  Set the origin **Property** to **StoreId** and the target **Property** to **LocationId**, and then select **Save**.

    ![](./media/image101.png)

5.  When **Successfully updated the relationship type** appears, select **Cancel**.

    ![](./media/image102.png)

6.  In the breadcrumb, select **Home**.

    ![](./media/image103.png)

**Create stockedAtProduct (Product to Inventory)**

7.  On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image104.png)

8.  Enter +++stockedAtProduct+++ as the **Name**, select **Product** as the **Origin entity type** and **Inventory** as the **Target entity type**, and then select **Add**.

    ![](./media/image105.png)

9.  On the canvas, select the **stockedAtProduct** label.

    ![](./media/image106.png)

10. Set the origin **Property** to **ProductId** and the target **Property** to **ProductId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image107.png)

**Create deliversTo (Shipment to Store)**

11. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image108.png)

12. Enter +++deliversTo+++ as the **Name**, select **Shipment** as the **Origin entity type** and **Store** as the **Target entity type**, and then select **Add**.

    ![](./media/image109.png)

13. On the canvas, select the **deliversTo** label.

    ![](./media/image110.png)

14. Set the origin **Property** to **ToStoreId** and the target **Property** to **LocationId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image111.png)

**Create contains (Shipment to Product)**

15. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image112.png)

16. Enter +++contains+++ as the **Name**, select **Shipment** as the **Origin entity type** and **Product** as the **Target entity type**, and then select **Add**.

    ![](./media/image113.png)

17. On the canvas, select the **contains** label.

    ![](./media/image114.png)

18. Set the origin **Property** to **ProductId** and the target **Property** to **ProductId**, and then select **Save**. When the success message appears, select **Cancel**, and then select **Home** in the breadcrumb.

**Create hasTelemetryReading (Refrigeration Unit to Refrigeration Telemetry)**

19. On the **Home** ribbon, select **+ Add relationship**.

    ![](./media/image115.png)

20. Enter +++hasTelemetryReading+++ as the **Name**, select **Refrigeration Unit** as the **Origin entity type** and **Refrigeration Telemetry** as the **Target entity type**, and then select **Add**.

    ![](./media/image116.png)

21. On the canvas, select the **hasTelemetryReading** label.

    ![](./media/image117.png)

22. Set the origin **Property** to **UnitId** and the target **Property** to **UnitId**, and then select **Save**.

    ![](./media/image118.png)

23. When **Successfully updated the relationship type** appears, select **Cancel**, and then select **Home** in the breadcrumb.

    ![](./media/image119.png)

**Important:** Select the properties exactly as listed. If the two properties hold different values, the relationship is created but finds no matches. Relationship names must be unique, which is why the Product-to-Inventory relationship is named **stockedAtProduct**.

**Checkpoint:** The canvas shows six relationships that connect the seven entity types.

## Exercise 4: Add business context

Metadata and rules tell AI agents what your data *means*: which locations are stores, what “low availability” means, and when a freezer has a problem. In this exercise, you add descriptions and business rules, and then save a version of the ontology.

### Task 1: Add descriptions to entity types

1.  In the **Explorer** pane, select **Store**. On the **Home** ribbon, select **View Entity Type details**.

    ![](./media/image120.png)

2.  On the **Configure** page, scroll down to the **Metadata** section, and then select **Edit**.

    ![](./media/image121.png)

3.  In the **Metadata** dialog, enter the following text in the **Description** field, and then select **Update**:

- +++Filtered locations binding where LocationType = STORE; priorityDefinition=Tier 1 stores require same-day response.+++

    ![](./media/image122.png)

4.  Verify that the description appears in the **Metadata** section, and then select **Home** in the breadcrumb.

    ![](./media/image123.png)

5.  In the **Explorer** pane, select **Frozen Product**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image124.png)

6.  In the **Metadata** section, select **Edit**. In the **Description** field, enter +++Filtered items binding where StorageClass = FROZEN.+++, and then select **Update**. Select **Home** in the breadcrumb.

    ![](./media/image125.png)

7.  In the **Explorer** pane, select **Inventory**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image126.png)

8.  In the **Metadata** section, select **Edit**.

    ![](./media/image127.png)

9.  In the **Metadata** dialog, under **Additional metadata**, select **+ Add** and add the following two key-value pairs. Then select **Update**.

| Key                             | Value                                                                                                                                                                                                               |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| +++On-Shelf Availability %+++   | +++On-shelf availability percentage is calculated by dividing the total ShelfAvailableUnits by the total ShelfCapacityUnits. If total ShelfCapacityUnits is zero, the result is blank to avoid division by zero.+++ |
| +++Low On-Shelf Availability+++ | +++On-Shelf Availability % less than 95+++                                                                                                                                                                          |

    ![](./media/image128.png)

10. Verify that both entries appear under **Additional metadata**, and then select **Home** in the breadcrumb.

    ![](./media/image129.png)

### Task 2: Add descriptions to two properties

A **property description** explains what the values in one column mean. You add descriptions to two properties:

| Entity type             | Property        | Description                          |
|-------------------------|-----------------|--------------------------------------|
| Refrigeration Telemetry | TemperatureC    | +++Temperature in Celsius+++         |
| Inventory               | InventoryStatus | +++0 is AT_RISK and 1 is HEALTHY.+++ |

**TemperatureC on Refrigeration Telemetry**

1.  In the **Explorer** pane, select **Refrigeration Telemetry**. On the canvas, select **…** on the entity type, and then select **Bind data**.

    ![](./media/image130.png)

2.  In the left pane, select **Properties**. In the **TemperatureC** row, select **Metadata**.

    ![](./media/image131.png)

    **Important:** Make sure that you select **Metadata** in the **TemperatureC** row. The screenshot highlights a different row.

3.  In the **Edit metadata for TemperatureC property** dialog, enter +++Temperature in Celsius+++ in the **Description** field, and then select **Update**.

    ![](./media/image132.png)

4.  Select **Save**. When **Entity type updated successfully** appears, select **Cancel**.

    ![](./media/image133.png)

**InventoryStatus on Inventory**

5.  In the **Explorer** pane, select **Inventory**. On the canvas, select **…** on the entity type, and then select **Bind data**.

    ![](./media/image134.png)

6.  In the left pane, select **Properties**. Scroll down to the **InventoryStatus** row, and then select **Metadata**.

    ![](./media/image135.png)

7.  In the **Edit metadata for InventoryStatus property** dialog, enter +++0 is AT_RISK and 1 is HEALTHY.+++ in the **Description** field, and then select **Update**.

    ![](./media/image136.png)

8.  Select **Save**. When **Entity type updated successfully** appears, select **Cancel**.

    ![](./media/image137.png)

**Why this matters:** Without these descriptions, an agent sees only a number in **InventoryStatus** and doesn’t know which value means “at risk”. With them, it can answer questions such as “Which inventory positions are at risk?” correctly.

### Task 3: Add business rules

**Rules** describe business logic in natural language. You link each rule to the entity types it applies to, so agents can find the rule and use it to ground their answers.

1.  Select **Home** in the breadcrumb. In the **Explorer** pane, under **Overview**, select **Rules**.

    ![](./media/image138.png)

2.  On the **Business rules** page, select **+ Create rule**.

    ![](./media/image139.png)

3.  On the **New rule** page, enter the following details:

    - **Name**: +++Cold-chain exception+++

    - **Definition**: +++A frozen product has a cold-chain exception when the temperature of the refrigeration unit storing it remains above the product’s maximum storage temperature for more than 20 minutes.+++

4.  Next to **Linked ontology elements**, select **+ Add**, select **Refrigeration Unit** and **Frozen Product**, and confirm. Then select **Create**.

    ![](./media/image140.png)

5.  The rule appears on the **Business rules** page. Select **New rule** to create the second rule.

    ![](./media/image141.png)

6.  Enter +++Inventory at risk+++ as the **Name** and the following **Definition**. Link **Store** and **Inventory**, and then select **Create**.

- +++A store inventory position is at risk when projected on-hand inventory falls below safety stock before the next scheduled delivery.+++

    ![](./media/image142.png)

7.  Select **New rule** to create the third rule.

    ![](./media/image143.png)

8.  Enter +++Late replenishment+++ as the **Name** and the following **Definition**. Link **Shipment**, and then select **Create**.

- +++A replenishment shipment is late when its estimated arrival is more than four hours after its scheduled arrival.+++

    ![](./media/image144.png)

9.  Verify that the **Business rules** page lists three rules with their linked ontology elements.

    ![](./media/image145.png)

### Task 4: Save a version

A **version** is a named snapshot of the whole ontology definition. You can restore it later, for example if a change doesn’t work out.

1.  In the upper-right corner of the ontology, select **Version history**.

    ![](./media/image146.png)

2.  In the **Version history** pane, select **+ New version**.

    ![](./media/image147.png)

3.  Enter +++v1-live-session+++ in the **Version name** field, and then select **Save**.

    ![](./media/image148.png)

4.  Verify the notification **Version created** and that **v1-live-session** is listed in the **Version history** pane. Close the pane.

    ![](./media/image149.png)

## Exercise 5: Explore the ontology

In this exercise, you explore the ontology in three ways, as in the Microsoft Learn tutorial *Ontology tutorial part 3: Explore the ontology*: canvas views, entity instances, and a materialized **graph**.

### Task 1: Explore the canvas views and entity instances

1.  Select **Home** in the breadcrumb. In the upper-right corner of the canvas, select **Full ontology** to see all entity types and relationships.

    ![](./media/image150.png)

2.  In the **Explorer** pane, select **Product**, and then select **Neighborhood**. The canvas shows only the entity types that are directly related to **Product**.

    ![](./media/image151.png)

3.  In the **Explorer** pane, select **Frozen Product**, and then select **Inheritance**. The canvas shows that **Frozen Product** is derived from **Product**, which has one derived type.

    ![](./media/image152.png)

    **Note:** If **Frozen Product** appears on its own, it wasn’t created with **Product** as its parent. Delete it and create it again, as described in Exercise 2, Task 3.

4.  In the **Explorer** pane, select **Product**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image153.png)

5.  Select the **Instances** tab. The list shows the product records from the **dimproducts** table. You didn’t copy any data: the ontology reads it from the bound table.

    ![](./media/image154.png)

    **Tip:** If instances don’t load, check that the source table exists with matching column names and that your account can read it.

### Task 2: Define entity type keys

The graph is **optional**: the ontology works without it. You add a graph when the *path* between things matters, for example “how does this store connect to these products?” Each entity type in the graph needs an **entity type key**, which is the column that uniquely identifies each record. You define keys for three entity types:

| Entity type | Entity type key |
|-------------|-----------------|
| Store       | LocationId      |
| Product     | ProductId       |
| Shipment    | ShipmentId      |

1.  Select **Home** in the breadcrumb. In the **Explorer** pane, select **Store**, and then select **View Entity Type details** on the ribbon.

    ![](./media/image155.png)

2.  On the **Configure** page, select **Define entity type key**.

    ![](./media/image156.png)

3.  In the **Add or edit key** dialog, under **Property list**, select **LocationId**, and then select **Save**.

    ![](./media/image157.png)

4.  Select **Home** in the breadcrumb. In the **Explorer** pane, select **Product**, and then select **View Entity Type details**.

    ![](./media/image158.png)

5.  Select **Define entity type key**.

    ![](./media/image159.png)

6.  Select **ProductId**, and then select **Save**.

    ![](./media/image160.png)

7.  Repeat steps 4 to 6 for **Shipment**: select **Define entity type key**, select **ShipmentId**, and then select **Save**.

    ![](./media/image161.png)

**Note:** You only need keys for the entity types that go into the graph. **Refrigeration Telemetry** comes from the eventhouse, and only lakehouse (delta) tables can be projected into the graph.

### Task 3: Materialize the graph

1.  Select **Home** in the breadcrumb, and then select **Manage graph** on the ribbon.

    ![](./media/image162.png)

2.  The **Configure Graph** page opens on **Choose what to project**. **Materialization status** shows **Graph not materialized**. In the **Entities** list, review the **Status** column:

    - **Store**, **Product**, and **Shipment** are **Eligible**, because you defined their keys.

    - The other entity types are **Ineligible**. Select **Ineligible** next to an entity type to see the reason (no entity type key, or an eventhouse source).

3.  Make sure that only **Store**, **Product**, and **Shipment** are selected. Select **\>** next to **Shipment** and verify that the **deliversTo** and **contains** relationships are selected. In the **Preview** pane, the selected entity types are blue. Select **Continue**.

    ![](./media/image163.png)

4.  On the **Projection summary** page, review the three entity types and two relationships, and then select **Materialize**.

    ![](./media/image164.png)

5.  A **Creating graph model** notification appears. Wait until **Materialization status** shows **Graph materialized** and a **Complete** refresh status. This usually takes a few minutes.

    ![](./media/image165.png)

    ![](./media/image166.png)

    **Note:** If materialization takes longer than 3 to 4 minutes, continue with Exercise 6 and return to Task 4 later.

### Task 4: Explore the graph with a path query

1.  Return to **RetailSalesOntology**, and on the ribbon select **Explore graph**. (You can also open the graph model **RetailSalesOntology_graph\_…** from your workspace and select **Query** \> **Query now**.)

2.  The graph queryset opens. On the right side, select the puzzle piece icon to expand the **Components** pane.

    ![](./media/image167.png)

3.  In the **Components** pane, under **Nodes**, select **Store**, **Product**, and **Shipment**. Under **Edges**, select **Shipment_Store** and **Shipment_Product**. The nodes and edges are added to the canvas.

    ![](./media/image168.png)

4.  On the ribbon, select **Path query**, and confirm **Switch** if prompted. Enter the following details, and then select **Run**:

    - **Start node**: **Store**

    - **End node**: **Product**

    - **Filter start node**: **City** = +++Seattle+++

    - **Max hops**: **2**

    ![](./media/image169.png)

    **Note:** The screenshots for this step and the next show a Store-to-Supplier query from the full lab. In this session, select **Product** as the **End node** and leave **Filter end node** empty.

5.  Review the result in the query canvas and in the **Results** pane. Each path goes **Store ← Shipment → Product**: it shows which products are shipped to the Seattle store.

    ![](./media/image170.png)

6.  Return to **RetailSalesOntology**.

## Exercise 6: Ask questions with the Ontology agent

The **Ontology agent (preview)** is an AI assistant inside the ontology. It reads your entity types, relationships, metadata, and rules, and queries the bound data: SQL for lakehouse tables and KQL for eventhouse tables.

### Task 1: Ask questions in natural language

1.  On the **Home** ribbon, select **Ontology agent**.

    ![](./media/image171.png)

2.  The **Ontology Agent** pane opens on the right. Verify that **Plan** mode is selected. In Plan mode, the agent can query and explain the ontology, but it doesn’t change anything.

    ![](./media/image172.png)

3.  In the **Say something** box, enter the following question, and then select the **Send** arrow:

- +++Which frozen products are stocked at Tier 1 stores in the West?+++

    ![](./media/image173.png)

4.  Review the answer. The agent interprets *frozen products* as products with **StorageClass = FROZEN** and lists three products (**Four Cheese Pizza**, **Vanilla Bean Ice Cream**, and **Wild Blueberries**), each stocked at **Seattle Market**, **Portland Market**, and **San Francisco Market**. Expand **Reasoning** to see how the agent used the ontology.

    ![](./media/image174.png)

5.  Enter the follow-up question, and then select **Send**:

- +++Which of those inventory positions are below safety stock?+++

    ![](./media/image175.png)

6.  Review the answer. **Vanilla Bean Ice Cream** is below safety stock at **Portland Market** (6 on hand, safety stock 18) and at **Seattle Market** (8 on hand, safety stock 20).

    ![](./media/image176.png)

7.  Enter the next question, and then select **Send**:

- +++Which affected stores had a qualifying refrigeration-temperature exception?+++

    ![](./media/image177.png)

8.  Review the answer. **San Francisco Market** and **Seattle Market** each had a cold-chain exception window, with one refrigeration unit involved.

    ![](./media/image178.png)

### Task 2: Answer the scenario question

1.  Enter the Zava scenario question, and then select **Send**:

- +++Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.+++

    ![](./media/image179.png)

2.  Review the answer. The agent combines inventory, telemetry, store, and shipment data through the ontology, and applies your definitions (Tier 1, on-shelf availability below 95%, and the cold-chain exception rule). **Seattle Market** meets all three conditions: one frozen product below safety stock, on-shelf availability of about **92.55%**, and a recent refrigeration-temperature exception. Its next inbound shipment is **SH-1001**.

    ![](./media/image180.png)

    **Note:** Answers can vary between runs, because the agent decides how to interpret terms such as *recent*. It states its assumptions in the answer.

## Exercise 7: Create and test a Fabric data agent over the ontology

The Ontology agent is a tool for the people who *build* the ontology. The Zava store operations team needs its own assistant that they can use without opening the ontology editor. In this exercise, you create a **Fabric data agent** named **Zava Ops Agent** and add **RetailSalesOntology** as its source.

How it works: the **ontology** provides the business meaning (entity types, relationships, descriptions, metadata, and rules). The **data agent** uses that meaning to understand a question, picks the right underlying source, and generates a read-only query: **SQL** for the lakehouse or **KQL** for the eventhouse. The query always runs with the signed-in user’s own permissions.

### Task 1: Create the data agent and connect the ontology

1.  In the left navigation bar, select your workspace **Fabric IQ Ontology-\<number\>**.

    ![](./media/image181.png)

2.  Select **+ New item**. In the **New item** pane, search for +++Data agent+++, and then select **Data agent**.

    ![](./media/image182.png)

3.  In the **Create data agent** dialog, enter +++Zava Ops Agent+++, and then select **Create**.

    ![](./media/image183.png)

4.  On the **Build your data agent** page, select **Add an ontology**. (You can also select **Add sources** \> **Ontology** in the **Explorer** pane.)

    ![](./media/image184.png)

5.  In the **OneLake catalog** window, select **RetailSalesOntology**, and then select **Add**.

    ![](./media/image185.png)

6.  In the **Explorer** pane, expand **RetailSalesOntology** and **Ontology data sources**. Review the seven entity types and the two underlying data sources: **IQ_Lakehouse** and **TelemetryDataEH**.

    ![](./media/image186.png)

**Checkpoint:** The data agent shows **RetailSalesOntology** as a source, with the lakehouse and the eventhouse listed under **Ontology data sources**.

### Task 2: Add agent instructions and set the runtime

1.  On the **Home** ribbon, select **Agent instructions**.

    ![](./media/image187.png)

2.  In the **Agent instructions** pane, enter the following text:

- +++You are the Zava Ops Agent for the Zava store operations team. Answer questions about stores, products, inventory, shipments, refrigeration units, and refrigeration telemetry. Use the business definitions, metadata, and rules in RetailSalesOntology. When a question uses a vague term such as “recent”, state the assumption you used. Show store and product names, not only IDs. Present lists as tables, sorted by the most urgent issue first. If the data can’t answer the question, say so instead of guessing.+++

    ![](./media/image188.png)

3.  On the ribbon, next to **Runtime**, select **Preview**.

- **Important:** Microsoft recommends the **Preview** runtime when an ontology is the data source. With the **Standard** runtime, the agent can fail to find the join path between entity types and return no data.

**Tip:** Keep shared business definitions, such as *Tier 1* or *Low On-Shelf Availability*, in the **ontology**, not in the agent instructions. Then every agent that uses the ontology gets the same definitions.

### Task 3: Test the data agent

In each step, enter the prompt in the **Ask a question to test the data agent’s response** box, and then select the **Send** arrow. After each answer, expand the steps under it to see which source the agent used and the query that it generated.

1.  Enter the following prompt:

- +++Which frozen products are stocked at Tier 1 stores in the West?+++

    ![](./media/image189.png)

2.  Review the answer. The agent returns a table of the three frozen products (**Four Cheese Pizza**, **Wild Blueberries**, and **Vanilla Bean Ice Cream**) and the Tier 1 West stores that stock them.

    ![](./media/image190.png)

3.  Scroll down to see the detailed results table that the agent returned.

    ![](./media/image191.png)

4.  Enter the follow-up prompt:

- +++Which of those inventory positions are below safety stock?+++

    ![](./media/image192.png)

5.  Try the following prompts. Each one tests a different part of the ontology:

    - **Business definition from the metadata:** +++What is the on-shelf availability of frozen products for each store? Flag the stores with low on-shelf availability.+++

    - **Telemetry from the eventhouse (KQL):** +++Which refrigeration units in Seattle had the highest temperature readings?+++

    - **Shipments:** +++What inbound shipments are expected for Seattle Market, and when do they arrive?+++

6.  Ask the scenario question in two parts. The data agent sends each question to one underlying source, so it doesn’t combine the lakehouse and the eventhouse in a single query:

    - +++Which Tier 1 stores in the West have frozen products below safety stock and on-shelf availability below target? Show the next inbound shipment for each store.+++

    - +++For those stores, did any refrigeration unit stay above -18 °C for more than 20 minutes recently?+++

- Compare the result with the Ontology agent’s answer in Exercise 6.

7.  To start a new conversation at any time, select **Clear chat** (the brush icon at the top of the test pane).

**More prompts to try (optional):**

- +++Which stores have a cold-chain exception according to the Cold-chain exception rule?+++

- +++List the late replenishment shipments and how late each one is.+++

- +++Which products are stocked at the most stores?+++

- +++Summarize the inventory health of Portland Market.+++

**Troubleshooting:** If an answer looks wrong or ignores a definition, select **…** next to **RetailSalesOntology** in the **Explorer** pane and select **Download ontology context** to check what the agent received. If you changed the ontology, select **Refresh**; otherwise, the agent picks up ontology changes within about 10 minutes.

### Task 4: Publish the data agent

1.  On the **Home** ribbon, select **Publish**.

2.  Enter the following description, and then select **Publish**:

- +++Answers Zava store operations questions about store inventory, safety stock, on-shelf availability, inbound shipments, refrigeration units, and freezer telemetry, using the RetailSalesOntology business definitions and rules.+++

3.  Verify that the agent is published. You can switch between the **Draft** and **Published** versions from the menu in the upper-right corner.

**Note:** Colleagues need **Read** access to the ontology, the lakehouse, and the eventhouse. Sharing the agent doesn’t give access to the data, because queries always run with the user’s own permissions. After publishing, the agent can also be used from **Microsoft 365 Copilot**, **Teams**, **Copilot Studio**, and **Microsoft Foundry**.

## Exercise 8: Clean up

1.  In the left navigation bar, select your workspace, and then select **Workspace settings** in the upper-right corner.

2.  On the **General** tab, scroll down to **Delete workspace**, select **Remove this workspace**, and then confirm the deletion.

    ![](./media/image193.png)

**Note:** Deleting the workspace also deletes the ontology, the graph model, and the data agent. If you plan to try the optional extensions, do them before you clean up.

## Optional extensions

If you finish early, try these tasks before you clean up.

### Extension A: Add a Sale entity type from a semantic model with the Ontology agent

1.  In the workspace, select **Import** \> **Report, Paginated Report or Workbook** \> **From this computer**, and upload **C:\LabFiles\Lab1\SalesReport.pbix**.

2.  In **RetailSalesOntology**, select **Ontology agent** on the ribbon. In **Plan** mode, enter the following prompt, and then select **Send**:

- +++Create a new entity type called Sale, bound to data in the Sales table from the SalesReport semantic model inside this workspace.+++

3.  Review the plan in the agent’s response. Switch to **Act** mode, enter +++Apply the entity type plan+++, and then select **Send**.

4.  Select **Sale** in the **Explorer** pane, select **View Entity Type details**, and verify that **Sale** has the metrics **Gross Margin %** and **Net Sales**.

### Extension B: Organize entity types with a namespace

1.  On the **Home** ribbon, select **+ Namespace**. Enter +++ColdChain+++ as the name, and then select **Create**.

2.  Select **Refrigeration Unit** in the **Explorer** pane, and then select **View Entity Type details**. In the **Details** section, select the edit icon next to **Namespace**, and select **ColdChain**.

3.  Repeat step 2 for **Refrigeration Telemetry**.

**Summary**

In this lab, you built **RetailSalesOntology**, a business model of Zava’s store operations. You bound seven entity types, including the inherited **Frozen Product**, to a lakehouse and an eventhouse, connected them with six relationship types, and added metadata, business rules, and a saved version. You explored the ontology and materialized a graph to follow the path from a store to its products. The **Ontology agent** answered a cross-domain question without a single join, and you connected the same ontology to a **Fabric data agent**, tested it, and published it for the operations team.
