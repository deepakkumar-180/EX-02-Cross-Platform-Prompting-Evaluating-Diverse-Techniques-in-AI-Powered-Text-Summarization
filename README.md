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

# OUTPUT
# CHATGPT - PROMPTING RECHNIQUES
<H4>A. Zero-Shot Prompting</H4>
<H4>Prompt:</H4>

<H5>"Summarize the following article about Blockchain Technology in simple English for undergraduate students. Include its definition, working process, main features, and applications."</H5>

<H4>Generated Output:</H4>
<P>Blockchain is a digital ledger that stores information in blocks connected using cryptography. It operates through a decentralized network of computers called nodes. Each block contains transaction data and a unique hash that connects it to the previous block. Nodes verify transactions using consensus mechanisms such as Proof of Work and Proof of Stake. Blockchain provides security, transparency, and immutability. It is used in cryptocurrency, healthcare, supply chain management, and smart contracts.</P>
<H4>B. Few-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>Example 1:

Topic: Artificial Intelligence

Summary: Artificial Intelligence enables computers to perform tasks that normally require human intelligence.

Example 2:

Topic: Cloud Computing

Summary: Cloud Computing allows users to store and access data through the internet.

"Now summarize Blockchain Technology using the same short and simple format."</H5>
<H4>Generated Output:</H4>
<P>Topic: Blockchain Technology

Summary: Blockchain is a decentralized digital ledger that securely stores information in connected blocks. It uses cryptographic hashing and network validation to protect transactions. Its applications include cryptocurrency, healthcare, smart contracts, and supply chain management.</P>
<H4>C. Chain-of-Thought Prompting</H4>
<H4>Prompt:</H4>
<H5>"Identify the important concepts in Blockchain Technology, including its definition, blocks, hashing, nodes, consensus mechanisms, advantages, and applications. Organize these concepts logically and provide a clear summary for undergraduate students."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a decentralized technology used to store and manage digital information securely. First, transactions are collected and stored in blocks. Each block contains data, a timestamp, and a unique hash. The blocks are connected using previous block hashes.

Next, computers called nodes verify transactions through consensus mechanisms such as Proof of Work and Proof of Stake. After validation, transactions are added to the blockchain.

Blockchain provides decentralization, security, transparency, and immutability. It is widely used in cryptocurrency, healthcare, smart contracts, and supply chain management.</P>
<H4>D. Role-Based Prompting</H4>
<H4>Prompt:</H4>
<H5>"You are an experienced computer science teacher. Explain Blockchain Technology to undergraduate students using simple English, clear examples, and a short summary."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a digital record book that stores information securely. Imagine a classroom record book shared among many students. Everyone has a copy, and changes must be verified before they are accepted.

Similarly, blockchain stores information in blocks connected through cryptographic hashes. Computers called nodes verify transactions before adding them to the chain.

Its main advantages are security, transparency, and decentralization. For example, blockchain can help banks verify transactions and companies track products.</P>
# GOOGLE GEMINI – Prompting Techniques
<H4>A. Zero-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>"Summarize the article about Blockchain Technology in simple English. Explain its working, features, and applications."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a distributed digital ledger that records transactions securely across multiple computers. Information is stored in blocks linked through cryptographic hashes. Network participants called nodes verify transactions using consensus mechanisms. Blockchain provides decentralization, transparency, security, and immutability. It is used in digital currencies, healthcare, smart contracts, and supply chain management.</P>
<H4>B. Few-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>Example 1:

Topic: Artificial Intelligence

Summary: AI enables machines to perform intelligent tasks.

Example 2:

Topic: Cloud Computing

Summary: Cloud computing provides online storage and computing services.

Summarize Blockchain Technology in the same format.</H5>
<H4>Generated Output:</H4>
<P>Topic: Blockchain Technology

Summary: Blockchain is a decentralized system that records information in connected blocks. It uses cryptographic security and network verification to maintain trustworthy records. It supports cryptocurrency, smart contracts, healthcare, and supply chain applications.</P>
<H4>C. Chain-of-Thought Prompting</H4>
<H4>Prompt:</H4>
<H5>"Identify the main concepts of Blockchain Technology and organize them in a logical sequence before writing a student-friendly summary."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a decentralized digital ledger used to record transactions securely.
- Blocks store transaction information.
  
- Hashes connect blocks and protect data.
  
- Nodes maintain copies of the blockchain.
  
- Consensus mechanisms validate transactions.
  
- Decentralization removes dependence on a central authority.
Blockchain is useful in finance, healthcare, supply chain management, and digital contracts. It improves transparency and security in digital transactions.</P>
<H4>D. Role-Based Prompting</H4>
<H4>Prompt:</H4>
<H5>"Act as a college computer science professor and explain Blockchain Technology to beginners with a simple real-world example."</H5>
<H4>Generated Output:</H4>
<P>Blockchain works like a shared digital notebook. Every participant can maintain a copy of the notebook, and new information is added only after verification.

The information is stored in blocks connected using cryptographic hashes. This makes unauthorized changes easy to detect. Blockchain is used in banking, product tracking, healthcare, and digital agreements.</P>
# CLAUDE – Prompting Techniques
<H4>A. Zero-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>"Write a short and accurate summary of Blockchain Technology for undergraduate students."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a distributed digital ledger that securely records transactions across multiple computers. It stores information in blocks connected through cryptographic hashes. Network nodes validate transactions using consensus mechanisms such as Proof of Work and Proof of Stake. Its major benefits include decentralization, transparency, security, and immutability. Applications include cryptocurrency, healthcare, smart contracts, and supply chain management.</P>
<H4>B. Few-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>Example 1:

Topic: Artificial Intelligence

Summary: AI enables machines to simulate human intelligence.

Example 2:

Topic: Cloud Computing

Summary: Cloud computing provides internet-based storage and computing services.

Write a similar summary for Blockchain Technology.</H5>
<H4>Generated Output:</H4>
<P>Topic: Blockchain Technology

Summary: Blockchain is a decentralized digital record system that stores transactions in connected blocks. It uses cryptography and network consensus to maintain secure and reliable records. It is useful in finance, healthcare, and supply chain management.</P>
<H4>C. Chain-of-Thought Prompting</H4>
<H4>Prompt:</H4>
<H5>"Consider the definition, architecture, working process, security features, and applications of blockchain. Organize these points and write a logical summary."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a distributed technology that maintains digital records across multiple computers. Transactions are stored in blocks containing data and cryptographic hashes.

Each block connects to the previous block, forming a secure chain. Network nodes verify transactions through consensus mechanisms before adding new blocks.

This process provides decentralization, transparency, and protection against unauthorized modifications. Blockchain has applications in cryptocurrency, healthcare, digital contracts, and product tracking.</P>
<H4>D. Role-Based Prompting</H4>
<H4>Prompt:</H4>
<H5>"You are a university lecturer. Explain Blockchain Technology to first-year computer science students using easy language and practical examples."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is similar to a shared record book that cannot be easily changed without detection.

For example, when a person sends cryptocurrency, the transaction is verified by computers in the network. Once approved, the information is stored in a block and linked to previous records.

Blockchain provides secure transactions without depending entirely on a central authority. It is also used for tracking products and managing digital agreements.</P>
# MICROSOFT COPILOT – Prompting Techniques
<H4>A. Zero-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>"Summarize Blockchain Technology in 100 words using simple English. Include its working, features, and applications."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a decentralized digital ledger that stores information in connected blocks. Each block contains transaction details and a unique cryptographic hash. Computers called nodes verify transactions using consensus mechanisms. This technology provides security, transparency, and immutability. It reduces the need for centralized authorities and supports trusted digital transactions. Blockchain is used in cryptocurrency, healthcare, smart contracts, and supply chain management.</P>
<H4>B. Few-Shot Prompting</H4>
<H4>Prompt:</H4>
<H5>Example 1:

Topic: AI

Summary: AI allows computers to perform tasks requiring human intelligence.

Example 2:

Topic: IoT

Summary: IoT connects physical devices to the internet for data sharing.

Summarize Blockchain using the same format.</H5>
<H4>Generated Output:</H4>
<P>Topic: Blockchain

Summary: Blockchain is a decentralized technology that securely stores information in connected blocks. It provides transparency, data protection, and reliable transaction verification.</P>
<H4>C. Chain-of-Thought Prompting</H4>
<H4>Prompt:</H4>
<H5>"Identify the important blockchain concepts, arrange them in a logical order, and prepare an easy-to-understand summary for students."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a digital ledger that stores transactions securely. First, transaction information is collected in blocks. Each block receives a unique hash and is connected to the previous block.

Next, network computers verify transactions through consensus mechanisms. Once approved, the block is added to the blockchain.

This structure provides security, transparency, and decentralization. Blockchain is used in banking, healthcare, smart contracts, and supply chain management.</P>
<H4>D. Role-Based Prompting</H4>
<H4>Prompt:</H4>
<H5>"Act as a computer science instructor and explain Blockchain Technology using simple examples suitable for undergraduate students."</H5>
<H4>Generated Output:</H4>
<P>Blockchain is a technology that stores information in a shared digital record book.

For example, when a company sends a product to a customer, blockchain can record each stage of its journey. This allows participants to verify the product's movement.

Blockchain uses connected blocks, cryptographic hashes, and network verification to protect information. It is useful in finance, healthcare, and supply chain management.</P>
# COMPARISION TABLE
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/cda232fa-b3cb-45a6-b90a-fdc975a914fe" />

# RESULT

The experiment was successfully completed by evaluating four prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought, and Role-Based) across four AI platforms (ChatGPT, Google Gemini, Claude, and Microsoft Copilot) for text summarization.

The generated summaries were compared based on accuracy, coherence, simplicity, and speed. The results showed that each prompting technique has different advantages. ChatGPT with Role-Based Prompting was selected as the best overall combination because it generated clear, well-organized, accurate, and student-friendly summaries of Blockchain Technology.
