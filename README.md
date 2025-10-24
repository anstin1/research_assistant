# Research Assistant

A sophisticated AI-powered research assistant built with LangGraph that generates multiple analyst personas to conduct parallel interviews and synthesize comprehensive research reports.

## Overview

This research assistant leverages the power of LangGraph to create a multi-agent system that simulates a team of analysts conducting research on any given topic. The system generates diverse analyst personas, conducts parallel interviews with AI experts, and synthesizes the findings into a comprehensive report.

## Features

- **Multi-Agent Architecture**: Creates multiple AI analyst personas with different perspectives and expertise areas
- **Human-in-the-Loop**: Allows human feedback to refine analyst selection and focus areas
- **Parallel Interview Processing**: Conducts multiple interviews simultaneously using LangGraph's Send API
- **Intelligent Information Retrieval**: Integrates web search (Tavily) and Wikipedia for comprehensive information gathering
- **Automated Report Generation**: Synthesizes interview findings into structured, well-cited reports
- **State Management**: Maintains conversation state and allows for iterative refinement

## Architecture

The system consists of three main components:

### 1. Analyst Generation (`GenerateAnalystsState`)
- Creates diverse analyst personas based on research topic
- Supports human feedback for analyst refinement
- Uses structured output to ensure consistent analyst profiles

### 2. Interview Conduct (`InterviewState`)
- Manages conversation flow between analysts and AI experts
- Performs parallel web and Wikipedia searches
- Generates questions and answers based on retrieved context
- Saves interview transcripts and generates section reports

### 3. Report Synthesis (`ResearchGraphState`)
- Combines all analyst findings into a cohesive report
- Generates introduction and conclusion sections
- Consolidates sources and citations
- Produces final formatted report

## Dependencies

```python
langgraph
langchain_openai
langchain_community
langchain_core
tavily-python
wikipedia
```

## Environment Variables

The system requires the following API keys:

- `OPENAI_API_KEY`: For GPT-4o model access
- `LANGSMITH_API_KEY`: For tracing and monitoring (optional)
- `TAVILY_API_KEY`: For web search functionality

## Usage

### Basic Usage

```python
# Set up the research parameters
max_analysts = 3
topic = "The benefits of adopting LangGraph as an agent framework"
thread = {"configurable": {"thread_id": "1"}}

# Run the complete research workflow
for event in graph.stream({"topic": topic, "max_analysts": max_analysts}, thread, stream_mode="values"):
    analysts = event.get('analysts', '')
    if analysts:
        for analyst in analysts:
            print(f"Name: {analyst.name}")
            print(f"Affiliation: {analyst.affiliation}")
            print(f"Role: {analyst.role}")
            print(f"Description: {analyst.description}")
            print("-" * 50)
```

### Human Feedback Integration

```python
# Provide feedback to refine analysts
graph.update_state(thread, {
    "human_analyst_feedback": "Add in someone from a startup to add an entrepreneur perspective"
}, as_node="human_feedback")

# Continue execution with refined analysts
for event in graph.stream(None, thread, stream_mode="values"):
    # Process updated analysts
    pass
```

### Final Report Generation

```python
# Retrieve and display the final report
final_state = graph.get_state(thread)
report = final_state.values.get('final_report')
Markdown(report)
```

## Key Components

### Analyst Class
```python
class Analyst(BaseModel):
    affiliation: str  # Primary affiliation of the analyst
    name: str        # Name of the analyst
    role: str        # Role in the context of the topic
    description: str # Focus, concerns, and motives
```

### Interview Flow
1. **Question Generation**: Analyst asks contextually relevant questions
2. **Information Retrieval**: Parallel web and Wikipedia searches
3. **Answer Generation**: AI expert responds using retrieved context
4. **Conversation Management**: Continues until max turns or completion signal
5. **Section Writing**: Generates structured report sections

### Report Structure
- **Introduction**: Compelling overview of the topic
- **Insights**: Consolidated findings from all analysts
- **Sources**: Comprehensive citation list
- **Conclusion**: Summary and key takeaways

## Workflow Diagram

The system uses LangGraph to create a sophisticated workflow:

1. **Analyst Creation** → **Human Feedback** → **Interview Conduct** (parallel)
2. **Report Writing** → **Introduction Writing** → **Conclusion Writing** (parallel)
3. **Final Report Assembly**

## Customization

### Modifying Analyst Types
Adjust the `analyst_instructions` prompt to change how analysts are generated:

```python
analyst_instructions = """You are tasked with creating a set of AI analyst personas..."""
```

### Changing Information Sources
Modify the search functions to include additional sources:

```python
def search_custom_source(state: InterviewState):
    # Add your custom search logic
    pass
```

### Adjusting Interview Length
Control the number of conversation turns:

```python
max_num_turns = 2  # Adjust as needed
```

## Output Format

The system generates structured reports in Markdown format with:
- Clear section headers
- Numbered citations
- Comprehensive source lists
- Professional formatting

## Error Handling

The system includes robust error handling for:
- Missing API keys
- Search failures
- Conversation state management
- Report generation issues

## Performance Considerations

- Uses parallel processing for interviews via LangGraph's Send API
- Implements memory management with MemorySaver
- Optimizes search results with configurable limits
- Supports streaming for real-time progress monitoring

## Future Enhancements

Potential improvements include:
- Additional information sources (academic papers, news articles)
- Custom analyst persona templates
- Advanced citation management
- Export to various formats (PDF, Word, etc.)
- Integration with additional AI models

## License

This project is designed for educational and research purposes. Please ensure compliance with API terms of service for all integrated services.

## Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests to improve the research assistant functionality.
