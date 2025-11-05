<img width="1521" height="640" alt="Screenshot 2025-10-18 053826" src="https://github.com/user-attachments/assets/a7222898-1cee-4bb7-be90-0ee08397c868" />
# n8n_AI_Agent_creation_helper

**Overview**

• A **Slack**-based AI assistant that helps users **create complete n8n workflow ** specifications.

• Automates requirement gathering and workflow design through **two AI agents** powered by **OpenAI and Anthropic Claude APIs**.

• Designed for product teams and automation **engineers** who want to build n8n workflows using natural conversation in Slack.

**Key Features**

1. Slack Integration for direct chat-based interaction and workflow generation.

2. AI Agent 1 (Requirements Specialist) gathers clear, actionable automation requirements in JSON format.

3. AI Agent 2 (Workflow Builder Expert) converts finalized requirements into detailed n8n node-by-node implementation instructions.

4. Multi-Model AI Support using both OpenAI GPT-4.1-mini and Claude Sonnet 4 for complementary reasoning.

5. Memory Node maintains short-term context for ongoing Slack conversations.

6. Automatic Transcription of uploaded voice messages using OpenAI Whisper API.

7. Structured Output Parser ensures all agent responses are valid JSON for smooth automation.

**AI Agent & API Key Integration**

• Requires valid OpenAI API Key and Anthropic API Key added under Credentials → OpenAI Account and Anthropic Account in n8n.

• Slack connection requires a Slack Bot Token configured in Credentials → Slack Account.

• Agents are connected through AI Language Model and Output Parser interfaces in n8n’s LangChain integration layer.

• All API communications are handled securely within n8n’s built-in credentials manager (no hardcoded secrets).

**Workflow Structure**

1. Slack Trigger – starts on user mention or message.

2. Switch Node – routes text or file inputs.

3. HTTP Request + Transcribe Node – downloads and converts voice messages into text using OpenAI.

4. AI Agent 1 (Requirements Specialist) – interprets user input, asks clarifying questions, and outputs JSON { "allreq": "yes|no", "message": ... }.

5. If Node – checks if requirements are complete (allreq=yes).

6. AI Agent 2 (Workflow Builder Expert) – generates step-by-step workflow design when ready.

7. Slack Message Node – posts the AI-generated response back to Slack thread.

8. Memory Buffer Node – preserves context for 15 recent messages to maintain conversation flow.

9. OpenAI and Anthropic Models – used alternately for reasoning, transcription, and structured workflow generation.

**Example Use Flow**

User mentions bot in Slack:
@n8n-helper I want to automate Google Sheet updates from new form entries.

Agent 1 asks 2–3 quick questions.

Once requirements are sufficient (allreq=yes), Agent 2 outputs detailed workflow steps.

Bot replies in thread with a ready-to-build n8n workflow plan.   
