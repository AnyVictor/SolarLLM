# Solar LLM

## User Story and EARS Requirements
|  | Description |
| --- | --- |
| **1** | I'm Sophia (CODE student) and i want to use SolarLLM for a class assignment (a presentation on cyber security in the AI age) and I don't want to spend money on Claude and the Langdock servers are down :( **EARS requirements：While a user is signed in as a CODE student, SolarLLM shall provide access free of charge.**| 
| **2** | As a student, I want to use an LLM hosted on the university's own servers, so that my prompts and data are not stored by US-based AI providers. **EARS requirements：(a) When a student submits a prompt, SolarLLM shall generate the response using the locally hosted model without sending the prompt to any external provider. (b) If the local model is unavailable, then SolarLLM shall display an error message and shall not forward the prompt to an external provider.**|
| **3** | As a student user, I want to be notified when solar power exceeds the target so I can get a response from the LLM. **EARS requirements：When the stored solar energy exceeds the threshold, the server shall send the user a banner notification that their queued messages are being processed.**|






## Description

SolarLLM is a small student project: a free chatbot for students at CODE University. It runs open-weights models (for example Llama, Mistral, or Qwen) on our own GPU server, so there are no API costs. The server is powered by the solar panel on campus, which means it is not always available and will not be as fast as commercial services. When there isn't enough power, requests wait in a queue until there is. We want to find out how far a setup like this can go, and whether it can offer students cheaper and more accessible AI.

---

## Architecture

![Solar LLM Architecture](.github/assets/solar-llm-architecture.png)

This is the full system. The three flows under [Communication Flow](#communication-flow) are zoomed-in views of this diagram.

---

### Components

| Component | Description |
| --- | --- |
| **UI** | Users can access the service from web browsers and mobile apps. |
| **DNS** | DNS translates human-friendly domain names (like solarllm.com) into IP addresses. |
| **Server** | The server (also called the backend server or orchestrator, because it coordinates the other components) handles requests from users, while reading, writing, and updating the database. It sends requests to the queue, receives responses from the GPU server, and subscribes to solar status data from the broker to decide when queued requests are released. |
| **Database** | Stores user data such as IP addresses, emails, names, conversations, etc. |
| **Message queue** | Every user request (message to the LLM) is added to the queue when it is created. Requests are only sent to the GPU server when solar power is sufficient. |
| **GPU server** | Uses open-weight LLMs to avoid API costs.  |
| **Solar panel** | Mounted on the roof of the Delta campus. Generates the renewable electricity that powers the GPU server. |
| **Microcontroller (OpenDTU)** | Collects status data from the solar inverter (e.g. current power in W and energy generated in kWh) and publishes it to the MQTT broker. |
| **MQTT broker** | Receives solar status data published by the microcontroller and forwards it to the server, which subscribes to it. |

### Communication Flow

The system architecture breaks down into three connected flows that keep user requests aligned with available green energy.
- Flow 1: Covers network ingress, detailing how a user client resolves the domain and connects to the backend server.
- Flow 2: Tracks the lifecycle of a prompt, showing how requests are saved, queued, processed by the GPU, and returned to the client.
- Flow 3: Shows how solar production of the solar panel is tracked and updated. It directly dictates the state of Flow 2, letting queued prompts pass to the GPU when power is high enough, or pausing the queue during low light until solar energy recovers.   

#### 1. Reaching the server

![Reaching the server](.github/assets/flow-1-reaching-the-server.png)

1. Users access the app through its domain URL (solarllm.com).
2. DNS translates the domain into the server’s IP address, so the user’s browser knows where to send requests.
3. The browser sends requests to the server over HTTPS (e.g. GET to load data, POST to send a prompt).
4. The server sends data back as a JSON response, and the UI displays it to the user.

#### 2. Handling a chat request

![Handling a chat request](.github/assets/flow-2-handling-a-chat-request.png)

1. The server reads data from and writes data to the database.
2. The database returns the data to the server.
3. Every message created by users goes into the queue.
4. The message is only passed to the LLM on the GPU server when the stored solar energy reaches the threshold.
5. The GPU server sends the response back to the server.

#### 3. Power monitoring

![Power monitoring](.github/assets/flow-3-power-monitoring.png)

1. The solar panel provides energy to the GPU server
2. The microcontroller with OpenDTU firmware reads how much power is available
3. It publishes the power level to the broker
4. The server subscribes to the publiusher so that it always knows the current power level
5. Based on the ammount of power, the server pauses or resumes the message queue

### Energy Supply

> *How the solar panel powers the GPU server, and what happens when there isn’t enough sun.*

- The GPU server relies directly on the power generated by the solar panel and operates only when sufficient power is available.
- During periods of insufficient sunlight (nights or weather conditions):
  - **Low power priority:** when there isn't enough sunlight to power the GPU server, the backend server can still accept student prompts and queue them.
  - **Dynamic model switching:** during low sun exposure the orchestrator can route prompts to smaller LLMs.
  - **Grid Fallback or energy storage:** In case of no sun exposure power could be also sourced from the energy grid or during peak sun hours the energy can be stored in a battery on campus.
