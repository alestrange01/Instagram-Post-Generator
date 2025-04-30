# CCAI Mini Project 1 – Instagram Post Generator

> **University project for the CCAI – Cognitive Computing Artificial Intelligence course**

## Overview

This project implements a graph-based agentic system to assist users in creating, revising, and planning Instagram posts. The system leverages reliable sources and generative AI techniques, automatically adapts to the user's language, and integrates trend analysis, source retrieval, content generation, and automated revision.

---
## 🧩 Challenges Faced
1. **Smart routing between search tools**  
   One of the main challenges was designing a robust logic to decide whether to use `Tavily` or `Wikipedia`, combining semantic interpretation (e.g., whether the topic is historical or emerging) with dynamic indicators such as `interest_score` and `spike_score` from Google Trends.

2. **Flexible human-in-the-loop interaction for planning**  
   It was necessary to design a smooth handling of user feedback during post planning. The system had to support not only full approvals or rejections, but also partial rejections (e.g., “change only the second topic”) or requests to change the logic of the sequence (from chronological to technical, etc.).

3. **Parallelization of article filtering for better performance**  
   Filtering articles for accuracy and quality was initially sequential and slow. Parallelization (e.g., using `Send` and `ToolNode`) was introduced to reduce latency and improve the user experience.
---

## Architecture and Technologies

- **Python 3.13**
- **LangGraph**: agentic orchestration via state graph
- **LangChain & LangChain OpenAI**: LLM and tool orchestration
- **OpenAI GPT-4o-mini**: generation, understanding, routing, validation
- **Tavily API**: up-to-date web search
- **Wikipedia API**: encyclopedic search
- **Google Trends (pytrends)**: topic popularity analysis
- **SQLite**: user memory and checkpoint persistence
- **Langfuse**: tracing and observability
- **Jupyter Notebook**: interactive development and testing

---

## 📌 Detailed Features

### 1. **Input and Language Handling**

- Automatic detection of user input language (ISO 639-1).
- All responses and topics are generated in the user's language.
- The system handles multilingual input (Italian, English, French, etc.).

### 2. **Smart Router**

- Analyzes user intent:
  - Explicitly provided topic
  - Request for suggestions
  - Request to schedule posts
  - Request to view scheduled posts
- Extracts a concise topic from user input.

### 3. **Topic Proposal and Validation**

- Suggests 3 original topics, avoiding repetitions and previously rejected/used topics.
- The user can approve or reject the proposed topics.
- If rejected, new topics are suggested and the rejected list is updated.

### 4. **Trend Analysis**

- Determines whether to analyze topic popularity via Google Trends.
- Computes two metrics:
  - **interest_score**: average popularity over the past year (0–100)
  - **spike_score**: recent spike in interest
- These metrics influence the source selection (Wikipedia vs Tavily).

### 5. **Source Selection (Search Router)**

- Chooses between:
  - **Wikipedia**: for historical/classical/definitional topics
  - **Tavily**: for news, trends, recent events, emerging technologies
- The choice is guided by both semantic analysis and trend metrics.

### 6. **Article Quality Filtering**

- Each article is evaluated independently using parallel workflow execution for faster performance, based on:
  - Accuracy
  - Quality and engagement
  - Topic relevance
  - Source reliability (if URL is provided)
- Only high-scoring articles are selected.

### 7. **Post Generation**

- Generates an original, Instagram-friendly post:
  - Catchy title (max 15 words)
  - Brief introduction
  - Content split into paragraphs/key points
  - Closing with a call to action
- The text is always in the user’s language.

### 8. **Critique and Revision**

- The post is evaluated by a “critic assistant” using self-reflection techniques:
  - Accuracy, quality, engagement, language consistency
  - Numbered and specific suggestions for improvement
- Revisions are applied selectively without rewriting the entire post.

### 9. **User Review and Feedback**

- The user can approve or request further revisions, providing feedback.
- The review-feedback cycle continues until the post is approved.

### 10. **Publishing and Memory**

- Approved posts are saved in the user's memory (SQLite).
- The system tracks used topics, published posts, and utilized sources.

### 11. **Future Post Planning**

- The user can request a post schedule.
- The system proposes a logical sequence of 3 topics, with justification.
- The user can accept, partially reject, or modify the plan (e.g., switch from logical to chronological sequencing).

### 12. **View Scheduled Posts**

- The user can ask to view their scheduled posts.


### 13. **State Reset**

- Reset function for testing and development: clears graph state and user memory.

---

## Graph Logic (Main Nodes)

- **input**: detects language and captures the user's message  
- **router**: decides the path (given topic, suggestion, scheduling, etc.)  
- **propose_topics**: suggests original topics  
- **user_validation**: handles user feedback on proposed topics  
- **analyze_trend**: determines whether to analyze topic popularity  
- **trend_tool_node**: performs Google Trends analysis  
- **search_router**: chooses between Wikipedia and Tavily  
- **search_tools_node**: performs source search  
- **filter**: evaluates article quality  
- **draft_article**: generates the Instagram post  
- **critic**: provides structured feedback  
- **revision**: applies targeted revisions  
- **review**: handles user feedback on the post  
- **publish**: saves the post and updates memory  
- **propose_posts**: proposes a sequence of topics for planning  
- **confirm_post_plan**: asks for confirmation of the planned topics  
- **save_planned_posts**: saves the post schedule  
- **show_planned_posts**: displays scheduled posts  

---

## Example Use Cases

- **Request to create a post schedule**

  > “Can you schedule my next posts?”
  > → Node `propose_posts` + `confirm_post_plan`: proposes a logical sequence of topics, asks for confirmation, and saves the plan.

- **Request to check if a schedule exists**

  > “Do I have any posts scheduled for next week?”
  > → Node `show_planned_posts`: displays the list of scheduled posts.

- **Request for topic suggestions, some rejected, others accepted**

  > “Suggest some interesting topics on artificial intelligence.”
  > → Node `propose_topics` + `user_validation`: the user can reject or accept topics, and the cycle continues until a topic is chosen.  
  > The review process then begins.

- **Provide a topic meant for Wikipedia search**

  > “Write an article about the history of neural networks.”
  > → Node `search_router`: recognizes the encyclopedic nature of the topic and uses Wikipedia.  
  > The review process then begins.

- **Provide a topic meant for Tavily search**

  > “Write an article about AutoSAM by Meta, using online sources.”
  > → Node `search_router`: detects that the topic is recent/trending and uses Tavily.  
  > The review process then begins.

- **Provide a full article directly**

  > The user provides a complete text or article.
  > → The system evaluates whether it's already a complete post or needs review/feedback.  
  > The review process then begins.

---

## Graph Visualization

The notebook automatically generates a visualization of the agentic graph using a Mermaid diagram or PNG format, showing all nodes and conditional transitions.  
**Example output:**  
![Graph visualization](graph.jpeg)

## Execution

1. Clone the repository and install the requirements (`pip install ...`).
2. Add your API keys in `api_keys.py`.
3. Launch the notebook `ProjectCCAI.ipynb` and run the cells.
4. Interact through user inputs or the provided example commands.

---
## 🚀 Future Developments

- **Automatic publishing after approval**: The agent could be extended to automatically publish the post once it has been approved by the user.
- **User profile-based personalization**: Integrate a preference model (e.g., style, length, tone) to tailor content generation to the user.
- **Support for multimedia content**: Enable the agent to suggest relevant images, graphics, or media to accompany the post.
- **Scheduling and automatic notifications**: Integrate a calendar or notification system to suggest optimal posting times and remind the user of scheduled posts.
---

**Project developed for the CCAI – Cognitive Computing Artificial Intelligence course**

