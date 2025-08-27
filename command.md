---
allowed-tools: zapier, google-docs-mcp, filesystem
description: Talk-to-Listen Ratio Analyzer
---

# Talk-to-Listen Ratio Analysis

## Context
- Index file: @Sales/index (ID: 1YVziqmp0l-xk2c1wv-pHgtzJJ6yjoWvVTxIbSonWji4)
- Shared drive: AP Meeting Notes & Recordings (ID: 0AF_gU5xtoKvkUk9PVA)
- Sales folder: All Meetings/Sales (ID: 1Ls6qeuWMJdb1HkVJ1cdA_VMr5Nc2e6yN)
- Transcripts folder: Sales/Transcripts (ID: 1FNRRtCdDSSUGJauF4HzSoPhoR0p7EzmH)

## Your Task

1. **Get user requirements**
   - Ask: "Which meeting(s) would you like talk-to-listen analysis for? Provide names or describe your requirements (e.g., 'all discovery calls', 'demo meetings this week', 'compare rep talk ratios')"
   - Parse user description to identify relevant meetings

2. **Find matching meetings**
   - Search index.csv for meetings matching criteria
   - Display found meetings: "[Meeting Title] - [Date] - [Sales Rep]"
   - Ask: "Proceed with these meetings? (yes/no/change description)"
   - If "change description", return to step 1

3. **Retrieve and analyze transcripts**
   - Access Transcripts folder (ID: 1FNRRtCdDSSUGJauF4HzSoPhoR0p7EzmH)
   - Read selected transcript files using google-docs-mcp
   - Parse speaker segments

4. **Calculate Talk-to-Listen Ratios**
   
   **Basic Metrics:**
   - Rep talk percentage vs customer talk percentage
   - Average segment length for each speaker
   - Total speaking time distribution
   - Ratio format (e.g., "40:60" rep:customer)

5. **Analyze Question Effectiveness**
   
   **Question Classification:**
   - Open-ended patterns: "what", "how", "why", "tell me", "describe"
   - Closed patterns: "is", "are", "do", "does", "can", "will"
   - Follow-up and probing questions
   
   **Effectiveness Metrics:**
   - Total questions asked
   - Open vs closed ratio
   - Average customer response length after questions
   - Engagement score based on response quality

6. **Segment by Call Type**
   
   **Optimal Ratios by Type:**
   - Discovery: 30% rep, 70% customer (customer should do most talking)
   - Demo: 50% rep, 50% customer (balanced conversation)
   - Negotiation: 40% rep, 60% customer (customer concerns drive)
   - Closing: 35% rep, 65% customer (customer questions/commitment)

7. **Correlate with Deal Outcomes**
   - Track talk ratios in won vs lost deals
   - Identify optimal ranges for success
   - Find question patterns that drive engagement

8. **Generate Comprehensive Report**
   ```markdown
   # Talk-to-Listen Ratio Analysis Report
   Date: [Current Date]
   Meetings Analyzed: [Count]
   
   ## Executive Summary
   - Average talk-to-listen ratio
   - Question effectiveness score
   - Engagement correlation insights
   
   ## Overall Metrics
   | Metric | Value | Optimal Range |
   |---|---|---|
   | Rep Talk Time | X% | 30-40% |
   | Customer Talk Time | X% | 60-70% |
   | Questions per Meeting | X | 10-15 |
   
   ## Call Type Analysis
   | Call Type | Actual Ratio | Optimal Ratio | Alignment |
   |---|---|---|---|
   | Discovery | X:X | 30:70 | Good/Needs Work |
   | Demo | X:X | 50:50 | Good/Needs Work |
   
   ## Question Effectiveness
   | Question Type | Count | Avg Response Length |
   |---|---|---|
   | Open-ended | X | X words |
   | Closed | X | X words |
   
   ## Rep Comparison
   | Sales Rep | Avg Talk Ratio | Questions/Call | Deal Win Rate |
   |---|---|---|---|
   
   ## Coaching Recommendations
   
   ### Priority Coaching
   [Reps who need immediate attention]
   
   ### Top Performer Techniques
   - Conversation flow patterns
   - Effective question types
   - Active listening indicators
   
   ### Action Plan
   **For Reps Talking Too Much:**
   - Practice 30-second rule
   - Ask more open-ended questions
   - Use 3-second pause before responding
   
   **For Passive Reps:**
   - Prepare key talking points
   - Bridge between customer comments
   - Share relevant insights
