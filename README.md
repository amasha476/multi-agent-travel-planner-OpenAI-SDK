#  Multi-Agent Travel Planner (Python + OpenAI SDK)

A multi-agent travel planning system built using the **OpenAI MCP framework**, featuring multiple specialized travel-planning agents running in parallel, supervised by a *selector agent* and protected by *tone & safety guardrails*.

This system takes a **user’s travel interest + rough budget**, generates three different travel plans, and then selects the most suitable plan automatically.

---

##  Features

###  Three Specialized Travel Planner Agents  
Runs in parallel:

1. **Budget-Friendly Travel Planner**  
   - Low-cost hotels  
   - Budget transport (public transit, walking, bikes)  
   - Street food, local cafes, inexpensive restaurants  
   - No luxury recommendations  

2. **Luxury Travel Planner**  
   - Five-star hotels  
   - Fine dining and premium experiences  
   - Private taxis, rideshares, or first-class options  
   - Polished and premium tone  

3. **Relaxation / Wellness Travel Planner**  
   - Spas, meditation centers, yoga  
   - Nature walks, quiet sightseeing  
   - Calm, soothing schedule  
   - Comfortable, low-stress transport  

##  Techniques Used

###  1. Multi-Agent Architecture  
The system uses multiple specialized agents, each with its own instruction set and behavior persona.  
This ensures:
- Better specialization  
- Higher-quality travel plans  
- Faster execution using parallel processing  

###  2. Parallel Execution with `asyncio.gather()`  
All three travel planners run **concurrently**, significantly improving performance and response time.

###  3. Instruction Engineering  
Each agent has detailed, strict, role-specific instructions that enforce:
- Tone  
- Content structure  

This ensures each itinerary remains aligned with the planner type (budget, luxury, wellness).

###  4. Pydantic Models for Guardrail Validation  
A `ToneCheckOutput` Pydantic model enforces a strict schema for:
- Whether tone violations occurred  
- What issues were detected  

This gives clean, structured validation.

###  5. Input Guardrails (`@input_guardrail`)  
Guardrails intercept messages **before** the selector agent processes them.  
This is critical to avoid:
- Unsafe instructions  
- Unprofessional tone  
- Illegally suggested activities  

###  6. Plan Selector Agent  
Uses rule-based instruction tuning to:
- Evaluate all generated plans  
- Focus heavily on user budget  
- Return **only the most suitable plan** with no explanation  

This final step automates the decision-making process.

---

##  Importance of Guardrails & Tone Check

###  Why Guardrails Matter
Guardrails ensure that **every piece of content generated is safe, professional, and aligned with expected standards**.

Key benefits:
- Prevents unsafe or illegal travel suggestions  
- Avoids inappropriate or unrealistic recommendations  
- Protects user trust and ensures ethical output  
- Ensures system reliability even with ambiguous or tricky user inputs  

Guardrails act like a security filter before responses are used or displayed.

---

##  Importance of Tone Check

###  Ensures Professionalism  
The tone-check agent ensures that generated itineraries:
- Stay respectful  
- Maintain clarity  
- Avoid casual, rude, arrogant, or unprofessional language  

###  Avoids Unintended Tone Issues  
Sometimes LLMs may produce:
- Overly informal responses  
- Jokes in inappropriate contexts  
- Unintentionally harsh recommendations  

Tone-checking prevents these from reaching users.

### Enhances User Experience  

You can view the execution of the agents using trances in OpenAI account.

<img width="983" height="640" alt="image" src="https://github.com/user-attachments/assets/0345b905-e156-41a9-ace8-e208c5cce088" />


Here is one sample output.

<img width="560" height="662" alt="image" src="https://github.com/user-attachments/assets/79f65ef0-9a5e-4471-a479-9b1e04d25a8a" />

