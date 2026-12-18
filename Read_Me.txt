# Intelligent Shopping Agent
Agentic AI shopping assistant built with Langflow, IBM watsonx.ai and IBM Granite.

## Features
- Product Search Agent: compares price, rating and eco score
- Review Checker Agent: flags suspicious reviews
- Purchase advice: Buy now / Can wait

## How to run
1. Install Langflow Desktop (or `uv pip install langflow`).
2. Import `shopping_agent_flow.json`.
3. Add your own watsonx API key, Project ID and endpoint to the IBM watsonx.ai component.
4. Set the CSV paths in both tool components.
5. Open Playground and ask: "Suggest earbuds under ₹2000".

Note: the CSV files hold sample data for demonstration.