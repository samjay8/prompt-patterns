# Objective: Create a reusable prompt for text summarization

> [Text 1](https://www.un.org/en/global-issues/climate-change)

> [Text 2](https://medium.com/@maleeshadesilva21/an-introduction-to-data-pipelines-3b82f232c654)

### A weak point:
"Summarize this text."

---
### Model Output:

### Text 1:
Here’s a clear, concise summary of the **United Nations’ “Climate Change” global issues page** you linked to — based on the official text from the site:

---

### 🌍 **Climate Change – United Nations Summary**

**Climate change** is described by the United Nations as *the defining global issue of our time* — affecting the entire planet with far-reaching, serious consequences. Its key points are:

**1. What climate change is**
It refers to long-term changes in temperature and weather patterns. While such changes can occur naturally, modern climate change is overwhelmingly driven by human activities — mainly the burning of fossil fuels like coal, oil, and gas, which release greenhouse gases (GHGs) that trap heat in the atmosphere and warm the planet. ([United Nations][1])

**2. Human influence and greenhouse gases**
Since the Industrial Revolution, levels of key GHGs — especially carbon dioxide (CO₂) — have risen steadily, and average global temperatures have climbed with them. These changes are not only occurring but accelerating, driven by human emissions. ([United Nations][1])

**3. Impacts already happening**
Today’s effects include:

* Altered weather patterns (droughts, storms, heatwaves)
* Food and water insecurity
* Rising sea levels and coastal flood risks
* Greater difficulty in adapting to future impacts
  Climate change affects ecosystems and people globally and will become more damaging without strong action now. ([United Nations][1])

**4. Scientific understanding and reports**
The UN highlights scientific consensus — notably through the Intergovernmental Panel on Climate Change (IPCC) — showing human influence is unequivocal. Climate risks grow with every increment of warming. ([United Nations][1])

**5. International agreements and action**
The UN Framework Convention on Climate Change (UNFCCC), the **Kyoto Protocol**, and especially the **Paris Agreement** are key global efforts to reduce emissions and adapt to climate change. The Paris Agreement aims to keep warming *well below* 2 °C above pre-industrial levels and pursue efforts to limit it to 1.5 °C. ([United Nations][1])

**6. Choices now shape the future**
To avoid the worst impacts, rapid and sustained reductions in emissions are urgently needed — including cutting emissions almost in half by 2030 for a chance at staying within the 1.5 °C limit. ([United Nations][1])

---

Would you like a shorter bullets-only version or a version tailored for a presentation or report?

[1]: https://www.un.org/en/global-issues/climate-change?utm_source=chatgpt.com "Climate Change | United Nations"
---

### Text 2:
Here’s a concise summary of **“A Beginner’s Guide to Data Pipelines”** by Maleesha De Silva on *Medium*:

**What a Data Pipeline Is:**
A data pipeline is a system that moves data from various sources to a destination (like a data warehouse or data lake), transforming and optimizing it along the way so it can be used for analysis and business insights. ([Medium][1])

**Why They’re Needed:**
Organizations deal with vast amounts of data stored in different places. Data pipelines help bring this data together, process it, and store it in a single place so teams can analyze it faster and make data-driven decisions—especially when real-time insights, cloud storage, or multiple data sources are involved. ([Medium][1])

**Core Components:**

1. **Sources:** Where data originates (e.g., databases, CRMs, sensors).
2. **Processing Steps:** Transforming, cleaning, filtering, or aggregating data.
3. **Destination:** Where processed data is stored for analysis. ([Medium][1])

**Types of Data Pipelines:**

* **Batch Processing:** Moves large batches of historical data periodically.
* **Streaming:** Moves data continuously in real time. ([Medium][1])

**ETL vs ELT:**

* **ETL (Extract, Transform, Load):** Data is transformed before loading into the warehouse.
* **ELT (Extract, Load, Transform):** Raw data is loaded first, then transformed in the destination.
  Each has benefits depending on system capabilities and project needs. ([Medium][1])

*In short:* The article explains how data pipelines work, why they’re crucial for turning raw data into useful insights, and the basic methods for organizing and processing data in modern analytics systems. ([Medium][1])

[1]: https://medium.com/%40maleeshadesilva21/an-introduction-to-data-pipelines-3b82f232c654?utm_source=chatgpt.com "A Beginner’s Guide to Data Pipelines | by Maleesha De Silva | Medium"

---
## Refining it into a reusable pattern:
"Summarize the following text in 3 bullet points, focusing on the main arguments and ignoring examples."

---
### Model Output:
### Test 1:
Here’s a clear and concise summary of the **United Nations’ “Climate Change”** page in three focused bullet points — capturing the main arguments and **excluding specific examples**:

* **Human-caused climate change is urgent and driven largely by greenhouse gas emissions from burning fossil fuels.** It has already raised global temperatures and is increasing the frequency and severity of extreme weather and related impacts, making adaptation harder and costlier without immediate action. ([United Nations][1])

* **Limiting future warming requires rapid, deep emissions reductions and climate-resilient development.** To stay within safer temperature thresholds, greenhouse gas emissions must fall significantly this decade and reach net zero around mid-century, while also integrating mitigation with adaptation actions that bring broader societal benefits. ([United Nations][1])

* **International cooperation through legal frameworks such as the UNFCCC, the Paris Agreement, and scientific assessments like the IPCC is central to global efforts.** These mechanisms guide national commitments and policies to limit warming and enhance resilience, emphasizing that choices in the coming years will shape the future climate trajectory. ([United Nations][1])

[1]: https://www.un.org/en/global-issues/climate-change?utm_source=chatgpt.com "Climate Change | United Nations"

---
### Test 2:
Here’s a concise summary of the **Medium article “A Beginner’s Guide to Data Pipelines”** by Maleesha De Silva, focusing only on the main arguments and skipping examples:

* **Definition and Purpose**: A data pipeline is a system that moves data from sources to destinations, transforming and preparing it so it can be effectively analyzed and used for business decisions. ([Medium][1])

* **Core Structure**: Data pipelines consist of three essential components — sources where data originates, processing steps that clean/transform the data, and destinations (like data warehouses or lakes) where it is stored for analysis. ([Medium][1])

* **Types and Integration Methods**: There are two main pipeline types (batch and streaming), and two common data integration approaches (ETL and ELT), each with different workflows for handling extraction, transformation, and loading. ([Medium][1])

[1]: https://medium.com/%40maleeshadesilva21/an-introduction-to-data-pipelines-3b82f232c654 "A Beginner’s Guide to Data Pipelines | by Maleesha De Silva | Medium"

---
### Review:
The weak prompt produced a generic output, wherein the model touched on everything in the text wihtout having a specific focus or structure.

While the correctly reusable prompt generated a structured response that is specific and focus driven, hitting staright to the areas needed to be addressed, fulfilling its summarization.

---

