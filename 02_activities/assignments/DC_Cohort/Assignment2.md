# Assignment 2: Design a Logical Model and Advanced SQL

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

#### Submission Parameters:
* Submission Due Date: `November 12, 2025`
* Weight: 70% of total grade
* The branch name for your repo should be: `assignment-two`
* What to submit for this assignment:
    * This markdown (Assignment2.md) with written responses in Section 1 and 4
    * Two Entity-Relationship Diagrams (preferably in a pdf, jpeg, png format).
    * One .sql file 
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sql/pulls/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-two`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

***

## Section 1:
You can start this section following *session 1*, but you may want to wait until you feel comfortable wtih basic SQL query writing. 

Steps to complete this part of the assignment:
- Design a logical data model
- Duplicate the logical data model and add another table to it following the instructions
- Write, within this markdown file, an answer to Prompt 3


###  Design a Logical Model

#### Prompt 1
Design a logical model for a small bookstore. 📚

At the minimum it should have employee, order, sales, customer, and book entities (tables). Determine sensible column and table design based on what you know about these concepts. Keep it simple, but work out sensible relationships to keep tables reasonably sized. 

Additionally, include a date table. 

There are several tools online you can use, I'd recommend [Draw.io](https://www.drawio.com/) or [LucidChart](https://www.lucidchart.com/pages/).

**HINT:** You do not need to create any data for this prompt. This is a conceptual model only. 

#### Prompt 2
We want to create employee shifts, splitting up the day into morning and evening. Add this to the ERD.

#### Prompt 3
The store wants to keep customer addresses. Propose two architectures for the CUSTOMER_ADDRESS table, one that will retain changes, and another that will overwrite. Which is type 1, which is type 2? 

**HINT:** search type 1 vs type 2 slowly changing dimensions. 

```
Architecture A — Overwrite Address (No History)

Table: CUSTOMER_ADDRESS (Type 1)
- customer_id (PK, FK → CUSTOMER.customer_id)
- street
- city
- state_province
- postal_code
- country


There is only one row per customer in CUSTOMER_ADDRESS.
When a customer moves, we update the existing row with the new address.The old address is lost; only the current address is stored.This corresponds to a Type 1 slowly changing dimension, because changes overwrite the previous values and no address history is retained.

Architecture B — Keep Full Address History

Table: CUSTOMER_ADDRESS (Type 2)
- customer_address_id (PK, surrogate key)
- customer_id (FK → CUSTOMER.customer_id)
- street
- city
- state_province
- postal_code
- country
- start_date (when this address became valid)
- end_date (when this address stopped being valid, nullable)
- is_current (boolean flag: TRUE for the current address)


There can be multiple rows per customer, one for each historical address. When a customer moves: The current row’s end_date is set to the day before the change, and is_current becomes FALSE. A new row is inserted with the new address, a new start_date, end_date = NULL, and is_current = TRUE. This keeps a complete history of where the customer has lived over time.

This corresponds to a Type 2 slowly changing dimension, because address changes are stored as new rows, preserving history.

The overwrite architecture (one row per customer, no history) is Type 1.

The history-preserving architecture (multiple rows per customer with start/end dates) is Type 2.
```

***

## Section 2:
You can start this section following *session 4*.

Steps to complete this part of the assignment:
- Open the assignment2.sql file in DB Browser for SQLite:
	- from [Github](./02_activities/assignments/assignment2.sql)
	- or, from your local forked repository  
- Complete each question


### Write SQL

#### COALESCE
1. Our favourite manager wants a detailed long list of products, but is afraid of tables! We tell them, no problem! We can produce a list with all of the appropriate details. 

Using the following syntax you create our super cool and not at all needy manager a list:
```
SELECT 
product_name || ', ' || product_size|| ' (' || product_qty_type || ')'
FROM product
```

But wait! The product table has some bad data (a few NULL values). 
Find the NULLs and then using COALESCE, replace the NULL with a blank for the first column with nulls, and 'unit' for the second column with nulls. 

**HINT**: keep the syntax the same, but edited the correct components with the string. The `||` values concatenate the columns into strings. Edit the appropriate columns -- you're making two edits -- and the NULL rows will be fixed. All the other rows will remain the same.

<div align="center">-</div>

#### Windowed Functions
1. Write a query that selects from the customer_purchases table and numbers each customer’s visits to the farmer’s market (labeling each market date with a different number). Each customer’s first visit is labeled 1, second visit is labeled 2, etc. 

You can either display all rows in the customer_purchases table, with the counter changing on each new market date for each customer, or select only the unique market dates per customer (without purchase details) and number those visits. 

**HINT**: One of these approaches uses ROW_NUMBER() and one uses DENSE_RANK().

2. Reverse the numbering of the query from a part so each customer’s most recent visit is labeled 1, then write another query that uses this one as a subquery (or temp table) and filters the results to only the customer’s most recent visit.

3. Using a COUNT() window function, include a value along with each row of the customer_purchases table that indicates how many different times that customer has purchased that product_id.

<div align="center">-</div>

#### String manipulations
1. Some product names in the product table have descriptions like "Jar" or "Organic". These are separated from the product name with a hyphen. Create a column using SUBSTR (and a couple of other commands) that captures these, but is otherwise NULL. Remove any trailing or leading whitespaces. Don't just use a case statement for each product! 

| product_name               | description |
|----------------------------|-------------|
| Habanero Peppers - Organic | Organic     |

**HINT**: you might need to use INSTR(product_name,'-') to find the hyphens. INSTR will help split the column. 

2. Filter the query to show any product_size value that contain a number with REGEXP. 

<div align="center">-</div>

#### UNION
1. Using a UNION, write a query that displays the market dates with the highest and lowest total sales.

**HINT**: There are a possibly a few ways to do this query, but if you're struggling, try the following: 1) Create a CTE/Temp Table to find sales values grouped dates; 2) Create another CTE/Temp table with a rank windowed function on the previous query to create "best day" and "worst day"; 3) Query the second temp table twice, once for the best day, once for the worst day, with a UNION binding them. 

***

## Section 3:
You can start this section following *session 5*.

Steps to complete this part of the assignment:
- Open the assignment2.sql file in DB Browser for SQLite:
	- from [Github](./02_activities/assignments/assignment2.sql)
	- or, from your local forked repository  
- Complete each question

### Write SQL

#### Cross Join
1. Suppose every vendor in the `vendor_inventory` table had 5 of each of their products to sell to **every** customer on record. How much money would each vendor make per product? Show this by vendor_name and product name, rather than using the IDs.

**HINT**: Be sure you select only relevant columns and rows. Remember, CROSS JOIN will explode your table rows, so CROSS JOIN should likely be a subquery. Think a bit about the row counts: how many distinct vendors, product names are there (x)? How many customers are there (y). Before your final group by you should have the product of those two queries (x\*y). 

<div align="center">-</div>

#### INSERT
1. Create a new table "product_units". This table will contain only products where the `product_qty_type = 'unit'`. It should use all of the columns from the product table, as well as a new column for the `CURRENT_TIMESTAMP`.  Name the timestamp column `snapshot_timestamp`.

2. Using `INSERT`, add a new row to the product_unit table (with an updated timestamp). This can be any product you desire (e.g. add another record for Apple Pie). 

<div align="center">-</div>

#### DELETE 
1. Delete the older record for the whatever product you added.

**HINT**: If you don't specify a WHERE clause, [you are going to have a bad time](https://imgflip.com/i/8iq872).

<div align="center">-</div>

#### UPDATE
1. We want to add the current_quantity to the product_units table. First, add a new column, `current_quantity` to the table using the following syntax.
```
ALTER TABLE product_units
ADD current_quantity INT;
```

Then, using `UPDATE`, change the current_quantity equal to the **last** `quantity` value from the vendor_inventory details. 

**HINT**: This one is pretty hard. First, determine how to get the "last" quantity per product. Second, coalesce null values to 0 (if you don't have null values, figure out how to rearrange your query so you do.) Third, `SET current_quantity = (...your select statement...)`, remembering that WHERE can only accommodate one column. Finally, make sure you have a WHERE statement to update the right row, you'll need to use `product_units.product_id` to refer to the correct row within the product_units table. When you have all of these components, you can run the update statement.
*** 

## Section 4:
You can start this section anytime.

Steps to complete this part of the assignment:
- Read the article
- Write, within this markdown file, <1000 words.

### Ethics

Read: Boykis, V. (2019, October 16). _Neural nets are just people all the way down._ Normcore Tech. <br>
    https://vicki.substack.com/p/neural-nets-are-just-people-all-the

**What are the ethical issues important to this story?**

Consider, for example, concepts of labour, bias, LLM proliferation, moderating content, intersection of technology and society, ect. 


```
Vicki Boykis’ “Neural nets are just people all the way down” highlights a central ethical tension in modern AI development: the gap between the clean mathematical abstraction of machine learning and the messy, deeply human labour and judgment that make these systems work. Although neural networks are often described as automated and objective, Boykis shows that they depend on a large ecosystem of people whose work is usually invisible. The ethical issues in this story revolve around hidden labour, bias and power, content moderation, and the societal consequences of large-scale model proliferation.

A major ethical theme is the invisibility of human labour. Boykis describes how machine learning pipelines rely not only on algorithms but on layers of people—crowdworkers labeling data, content moderators sorting through violent or traumatic material, contractors cleaning datasets, and engineers constantly tuning and troubleshooting models. The dominant narrative in AI innovation emphasizes automation and intelligence, but the reality is that these systems depend on low-paid and often precarious work. Ethical concerns arise when these workers remain uncredited, undercompensated, or exposed to harmful content without adequate protections. This divide reinforces existing global inequalities: outsourced annotators in the Global South may perform emotionally taxing labour so that wealthy tech companies can develop refined products marketed as “autonomous.” Boykis’ argument reframes AI not as a purely technical achievement but as a sociotechnical system built on human effort.

A second ethical issue involves bias and the human fingerprints embedded in AI systems. Boykis emphasizes that models are shaped by the decisions, assumptions, and cultural contexts of the people who create and curate their training data. The myth of neutrality obscures the fact that datasets reflect societal inequalities, dominant norms, and omissions. When human annotators are given ambiguous instructions or unclear guidelines, their personal judgments become encoded into the model. This raises questions about accountability: if a model produces biased or harmful outputs, where in the chain—annotator, engineer, company—does responsibility lie? Boykis suggests that we cannot treat models as independent agents; they inherit the perspectives and limitations of the humans who touch every part of the process. Ethically, this demands more transparency about who labels data, how labels are defined, and what structural biases shape the datasets that underlie machine learning.

Related to this is the proliferation of large language models and the scale at which biases and errors propagate. Boykis highlights how the industry’s push to build ever-larger models increases dependence on massive datasets scraped from the web. These datasets inevitably include misinformation, harassment, stereotypes, and extremist content. When such models are released widely or integrated into products, their flaws also scale. The ethical concern is not just that LLMs are imperfect, but that they amplify and normalize patterns drawn from the internet at a societal level. As more applications rely on LLMs—customer service, search engines, writing tools—the underlying data choices become infrastructural. Boykis’ account reminds us that decisions made by a handful of developers or contractors can influence millions of downstream interactions.

Content moderation represents another ethical layer. Boykis details how human workers must constantly correct or filter AI outputs, especially for generative models. This work is often psychologically damaging and outsourced to people with few protections. While companies present AI as an escape from human fallibility, the truth is that humans are required to keep AI usable. The ethical issue is not only the emotional toll on moderators, but also the lack of transparency about how moderation guidelines are created, which political values shape them, and who gets to decide what counts as acceptable content. If a small group of companies controls these standards, their choices effectively become governance mechanisms for online speech and behaviour.

Finally, Boykis addresses the broader intersection of technology and society, emphasizing that neural networks are embedded in economic incentives, cultural narratives, and institutional power structures. The article critiques the hype-driven framing of AI as a revolutionary, quasi-magical tool, arguing that such narratives obscure the systemic impacts of model development: energy consumption, labour exploitation, and the concentration of technological power in a few corporations. The ethical question, then, is not only how AI works but who benefits from it, who bears the costs, and how society should distribute authority over these systems. Boykis invites readers to rethink AI not as a single technological breakthrough but as an assemblage of human decisions and resources, each carrying ethical implications.
```
