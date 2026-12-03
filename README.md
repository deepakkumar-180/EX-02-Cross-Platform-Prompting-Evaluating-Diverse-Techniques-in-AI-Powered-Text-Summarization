# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization
# NAME : DEEPAKKUMAR S
# REG NO : 212225230042
## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed
## Algorithm
1.Start the experiment.

2.Select the technical article on Blockchain Technology.

3.Choose four AI platforms: ChatGPT, Gemini, Claude, and Copilot.

4.Apply Zero-Shot Prompting to generate a summary without examples.

5.Apply Few-Shot Prompting by providing sample summaries.

6.Apply Chain-of-Thought Prompting by requesting an organized explanation of the important concepts.

7.Apply Role-Based Prompting by assigning the AI the role of a computer science teacher.

8.Generate summaries using each platform and prompting technique.

9.Compare the generated summaries based on accuracy, coherence, simplicity, and speed.

10.Prepare a comparison table and identify the best-performing combination.

11.Display the final result.
# INPUT ARTICLE:
# Title: The Basics of Blockchain Technology
<p>Blockchain is a distributed digital ledger that stores information in blocks connected using cryptography. It allows transactions to be recorded securely across a network of computers without depending on a central authority.

Each block contains transaction data, a timestamp, its own unique hash, and the hash of the previous block. Hashing provides security because changing information in a block changes its hash, making unauthorized modifications detectable.

Blockchain works through a peer-to-peer network of computers called nodes. These nodes maintain copies of the ledger and validate new transactions using consensus mechanisms such as Proof of Work (PoW) and Proof of Stake (PoS).

The main characteristics of blockchain include decentralization, transparency, security, and immutability. Decentralization removes the need for a single controlling authority, while transparency allows participants to verify transactions. Cryptographic techniques protect information, and immutability makes recorded information difficult to modify.

Blockchain is widely used in cryptocurrency, smart contracts, healthcare, supply chain management, and digital voting systems.

Thus, blockchain is an important technology that improves trust, security, and transparency in digital transactions and information sharing.</p>

## OUTPUT
# CHATGPT - PROMPTING RECHNIQUES
<H4>A. Zero-Shot Prompting</H4>
<H4>Prompt:</H4>
```
"Summarize the following article about Blockchain Technology in simple English for undergraduate students. Include its definition, working process, main features, and applications."

```
<H4>Generated Output:</H4>
<P>Blockchain is a digital ledger that stores information in blocks connected using cryptography. It operates through a decentralized network of computers called nodes. Each block contains transaction data and a unique hash that connects it to the previous block. Nodes verify transactions using consensus mechanisms such as Proof of Work and Proof of Stake. Blockchain provides security, transparency, and immutability. It is used in cryptocurrency, healthcare, supply chain management, and smart contracts.</P>
