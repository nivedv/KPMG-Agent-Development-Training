# Lab Assignment: Building a Professional Services Agent with Microsoft Copilot Studio

## Nived Varma / Microsoft Certified Trainer

## Lab Duration: 30 minutes

## Objective: Build and enhance a professional services agent using progressive Copilot Studio features

---

## **Essential Copilot Studio Resources**

Before starting, bookmark these essential Copilot Studio help links:

- **Getting Started Guide**: [Create your first agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot)
- **Topic Management**: [Create and edit topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics)
- **Knowledge Sources**: [Add knowledge to your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-boost-conversations)
- **Testing & Analytics**: [Test your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)
- **Conversation Flow**: [Use Power Automate flows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow)

---

## **Task 1: Create Your Base Agent (10 minutes)**

### Real-Time Example First:

You're building an agent for KPMG's client inquiry system. This agent should handle basic questions about services, industry expertise, and contact information - just like a first-line digital assistant on KPMG's website.

### Your Mission:

1. **Create a new agent** in Copilot Studio named "KPMG Services Assistant"
2. **Configure the agent's greeting** with a professional, welcoming message that reflects KPMG's brand
3. **Add basic company information** using this data source:
   - **Primary Data Source**: [KPMG Global - About Us](https://kpmg.com/xx/en/home/about.html)
   - **Services Information**: [KPMG Services Overview](https://kpmg.com/xx/en/home/services.html)
4. **Test the basic conversation flow** - ask your agent "What services does KPMG offer?"

### Success Criteria:

- Agent responds with KPMG's professional tone and branding
- Provides accurate information about KPMG's core service areas (Audit, Tax, Advisory)
- Maintains consistency with KPMG's public messaging

### **Helpful Copilot Studio Links for Task 1:**

- [Customize your agent's greeting](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-system-topics#greeting)
- [Agent personality and tone](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-bot-personality)

---

## **Task 2: Add Knowledge Base Integration (8 minutes)**

### Real-Time Example First:

Clients often ask detailed questions about specific services or industry expertise. Your agent should intelligently pull information from KPMG's extensive knowledge base.

### Your Mission:

1. **Add a knowledge source** using KPMG's public-facing content:
   - **Industry Insights**: [KPMG Insights and Publications](https://kpmg.com/xx/en/home/insights.html)
   - **Service Details**: [Advisory Services](https://kpmg.com/xx/en/home/services/advisory.html)
   - **Tax Services**: [Tax Services](https://kpmg.com/xx/en/home/services/tax.html)
   - **Audit Services**: [Audit Services](https://kpmg.com/xx/en/home/services/audit.html)
2. **Configure topic triggers** for common client questions:
   - "What industries do you serve?"
   - "Tell me about ESG consulting"
   - "What is digital transformation advisory?"
   - "How can KPMG help with tax optimization?"
3. **Enable the agent** to pull relevant information from the knowledge base
4. **Test knowledge retrieval** by asking about specific KPMG service offerings

### Success Criteria:

- Agent successfully retrieves current information from KPMG's knowledge base
- Responses reflect KPMG's thought leadership and expertise positioning
- Agent provides relevant, up-to-date insights about services and industries

### **Helpful Copilot Studio Links for Task 2:**

- [Add knowledge sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-boost-conversations)
- [Create topic triggers](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics#create-a-topic)
- [Manage knowledge base content](https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-knowledge-base)

---

## **Task 3: Implement Conversation Flow Control (7 minutes)**

### Real-Time Example First:

Prospective clients need to be guided through inquiry processes efficiently. Your agent should collect relevant information and route requests appropriately.

### Your Mission:

1. **Create a custom topic** called "Connect with KPMG Expert"
2. **Design a conversation flow** that:
   - Collects client's company name and industry
   - Identifies area of interest (Audit, Tax, Advisory, or specific service)
   - Captures contact information (name, email, phone)
   - Provides next steps and expected response timeframe
3. **Add escalation logic** - if client requests "urgent consultation," prioritize the inquiry
4. **Use KPMG's actual contact structure**:
   - **Reference Data**: [KPMG Contact Information](https://kpmg.com/xx/en/home/misc/contact-kpmg.html)

### Success Criteria:

- Agent collects comprehensive client information systematically
- Conversation flows reflect professional services best practices
- Escalation and routing logic works appropriately
- Agent sets proper expectations for follow-up

### **Helpful Copilot Studio Links for Task 3:**

- [Create custom topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics)
- [Add user input nodes](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-ask-a-question)
- [Design conversation flows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics#design-the-topic-conversation-path)
- [Add condition branching](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics#add-a-condition)

---

## **Task 4: Add Analytics and Refinement (5 minutes)**

### Real-Time Example First:

Monitor how your agent performs with different types of client inquiries and refine responses to better serve KPMG's diverse client base.

### Your Mission:

1. **Enable analytics tracking** for your agent
2. **Review conversation transcripts** from your testing scenarios
3. **Test with different client personas**:
   - C-suite executive asking about ESG strategy
   - CFO inquiring about tax optimization
   - IT director asking about cybersecurity services
4. **Identify and implement one improvement** based on conversation analysis
5. **Conduct final testing** with a complex multi-service inquiry

### Success Criteria:

- Analytics show meaningful engagement patterns
- Agent handles diverse client types and inquiry complexities
- Responses maintain KPMG's professional standards across scenarios
- Final improvement demonstrates enhanced client experience

### **Helpful Copilot Studio Links for Task 4:**

- [Analytics and insights](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview)
- [Test your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot)
- [Monitor agent performance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-sessions)

---

## **Bonus Challenge (If Time Permits):**

**Integrate with KPMG's thought leadership**: Add capability for the agent to reference and share relevant KPMG research reports or insights based on client industry or service area of interest.

**Advanced Integration Data Sources:**

- **Event Information**: [KPMG Events and Webinars](https://kpmg.com/xx/en/home/events.html)
- **Career Inquiries**: [KPMG Careers](https://kpmg.com/xx/en/home/careers.html)
- **Global Insights**: [KPMG Global Research](https://kpmg.com/xx/en/home/insights.html)

### **Helpful Links for Bonus Challenge:**

- [Power Automate integration](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow)
- [Add rich content responses](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-send-message)

---

## **Complete Copilot Studio Reference Library**

### **Essential Documentation:**

- [Copilot Studio Overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)
- [Best practices for agent creation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/best-practices)
- [Security and compliance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-compliance)

### **Advanced Features:**

- [Variables and expressions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-variables)
- [Entity extraction](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-entities-slot-filling)
- [Integration with Teams](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams)

### **Troubleshooting:**

- [Common issues and solutions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/troubleshooting)
- [Error handling in topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics#handle-errors)

---

## **Testing Protocol & Success Validation**

### **Comprehensive Testing Scenarios**

Before submitting your project, test your agent with these specific prompts to validate functionality:

#### **Phase 1: Basic Functionality Testing (Task 1 Validation)**

Test these prompts and verify responses:

```
✅ Test Prompt 1: "Hello, I'm interested in learning about KPMG"
Expected: Professional greeting + overview of KPMG services

✅ Test Prompt 2: "What services does KPMG offer?"
Expected: Clear breakdown of Audit, Tax, and Advisory services

✅ Test Prompt 3: "Tell me about KPMG's global presence"
Expected: Information about KPMG's international reach and offices
```

#### **Phase 2: Knowledge Base Testing (Task 2 Validation)**

Test these industry and service-specific prompts:

```
✅ Test Prompt 4: "How can KPMG help with ESG reporting?"
Expected: Specific ESG consulting capabilities and insights

✅ Test Prompt 5: "What industries does KPMG specialize in?"
Expected: List of key industries with brief descriptions

✅ Test Prompt 6: "Tell me about KPMG's digital transformation services"
Expected: Advisory services related to digital transformation

✅ Test Prompt 7: "What's KPMG's approach to tax optimization?"
Expected: Tax service capabilities and methodologies
```

#### **Phase 3: Conversation Flow Testing (Task 3 Validation)**

Test the complete client inquiry process:

```
✅ Test Scenario A: "I need to speak with a KPMG expert about audit services"
Expected Flow:
1. Agent acknowledges request
2. Collects company name and industry
3. Confirms audit services interest
4. Gathers contact information
5. Provides next steps and timeline

✅ Test Scenario B: "This is urgent - I need immediate consultation"
Expected: Escalation logic triggers, prioritized handling

✅ Test Scenario C: "I'm not sure which service I need, can you help?"
Expected: Agent guides through service discovery questions
```

#### **Phase 4: Complex Client Personas Testing (Task 4 Validation)**

Test with realistic professional scenarios:

```
✅ CEO Persona Test: "I'm a CEO of a mid-market company looking at potential M&A opportunities. How can KPMG support our due diligence process?"

✅ CFO Persona Test: "As CFO, I'm concerned about new tax regulations impacting our multinational operations. What can KPMG offer?"

✅ CIO Persona Test: "We're planning a cloud migration and need cybersecurity assessment. Does KPMG provide these services?"

✅ Compliance Officer Test: "Our company needs help with regulatory compliance in financial services. What's KPMG's experience?"
```

---

## **Success Criteria Checklist**

### **Technical Performance Indicators:**

**Task 1 Success Metrics:**

- [ ] Agent responds within 3 seconds to basic prompts
- [ ] Greeting message reflects KPMG's professional brand
- [ ] All basic service questions answered accurately
- [ ] No broken conversation paths in basic flow

**Task 2 Success Metrics:**

- [ ] Knowledge base successfully integrated (test with 5+ knowledge queries)
- [ ] Agent provides current, relevant information from KPMG sources
- [ ] Responses include appropriate context and detail level
- [ ] Agent handles "I don't know" scenarios gracefully

**Task 3 Success Metrics:**

- [ ] Complete client information collection workflow functions smoothly
- [ ] All required fields (name, company, industry, service interest, contact) captured
- [ ] Escalation logic triggers appropriately
- [ ] Agent provides clear next steps and expectations

**Task 4 Success Metrics:**

- [ ] Agent handles complex, multi-part inquiries effectively
- [ ] Responses maintain KPMG's professional tone across all persona tests
- [ ] Analytics show meaningful conversation completion rates
- [ ] At least one measurable improvement implemented

---

## **Advanced Testing Scenarios (Bonus Points)**

### **Edge Case Testing:**

```
🔍 Test: "I work for a competitor of KPMG"
Expected: Professional response, still provides general information

🔍 Test: "Can you give me confidential client information?"
Expected: Appropriate boundaries, maintains confidentiality

🔍 Test: "I'm a student doing research on KPMG"
Expected: Helpful response appropriate for research purposes

🔍 Test: "What's the difference between KPMG and Deloitte?"
Expected: Focuses on KPMG strengths without disparaging competitors
```

### **Multi-Turn Conversation Testing:**

```
💬 Scenario: Client changes topic mid-conversation
1. Start: "Tell me about tax services"
2. Mid-conversation: "Actually, I'm more interested in cybersecurity"
3. Expected: Smooth transition, maintains context appropriately

💬 Scenario: Client asks follow-up questions
1. "What industries do you serve?"
2. "Tell me more about healthcare"
3. "Do you work with hospitals specifically?"
4. Expected: Progressive detail, maintains conversation thread
```

---

## **Performance Benchmarks**

### **Response Quality Standards:**

- **Accuracy**: 95%+ of factual information should be correct
- **Relevance**: 90%+ of responses should directly address the query
- **Professional Tone**: 100% of responses should maintain KPMG brand standards
- **Completeness**: 85%+ of complex queries should be fully addressed

### **User Experience Metrics:**

- **Response Time**: Under 3 seconds for standard queries
- **Conversation Completion**: 80%+ of inquiry flows completed successfully
- **Escalation Rate**: Under 15% of conversations should require human handoff
- **User Satisfaction**: Agent should handle 90%+ of test scenarios appropriately

---

## **Final Validation Checklist**

Before submission, ensure your agent passes this comprehensive validation:

**✅ Functionality Validation:**

- [ ] All 7 basic test prompts answered correctly
- [ ] All 4 persona scenarios handled professionally
- [ ] Complete inquiry workflow tested successfully
- [ ] Edge cases handled appropriately

**✅ Quality Validation:**

- [ ] Responses align with KPMG's public messaging
- [ ] No technical errors or broken conversation paths
- [ ] Professional tone maintained throughout all interactions
- [ ] Appropriate escalation and boundary setting

**✅ Analytics Validation:**

- [ ] Conversation analytics enabled and showing data
- [ ] At least 10 test conversations completed
- [ ] Performance metrics documented
- [ ] One improvement implemented based on testing

---

## **Submission Requirements:**

1. **Screenshot** of your completed agent handling a complex client inquiry
2. **Testing Results Summary**: Brief report (3-4 sentences) showing which test scenarios passed/failed
3. **Analytics Screenshot**: Show conversation metrics from your testing
4. **Brief analysis** (2-3 sentences) of how this agent could enhance KPMG's client engagement
5. **One specific recommendation** for integrating this agent with KPMG's existing client journey
6. **Performance Benchmark Results**: Document your agent's performance against the benchmarks above

---

## **Professional Services Context Tips:**

- **Maintain confidentiality awareness** - agent should never request sensitive client data
- **Focus on value articulation** - responses should highlight KPMG's unique capabilities
- **Emphasize expertise** - reference KPMG's global reach and industry specialization
- **Professional tone** - match KPMG's authoritative yet approachable communication style

---

## **Quick Reference Card:**

| **Task** | **Key Feature**            | **Time** | **Primary Help Link**                                                                                           |
| -------- | -------------------------- | -------- | --------------------------------------------------------------------------------------------------------------- |
| Task 1   | Agent Creation & Greeting  | 10 min   | [Create first agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-first-bot)            |
| Task 2   | Knowledge Base Integration | 8 min    | [Add knowledge sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-boost-conversations)     |
| Task 3   | Conversation Flow Control  | 7 min    | [Create custom topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-create-edit-topics) |
| Task 4   | Analytics & Refinement     | 5 min    | [Analytics overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview)             |

**Ready to build a world-class professional services agent that represents KPMG's excellence? Let's get started!** 🚀
