# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm
1.Article Selection: Select a 500-word technical article on "The Basics of Blockchain Technology" as the input.

2.Goal Definition: Identify the target audience as undergraduate students and define the objective of producing a simple and accurate summary.

3.Basic Prompt: Provide a simple instruction asking the AI to summarize the article.

4.Role Prompt: Assign a specific role, such as a technical content writer, to the AI.

5.Context Prompt: Provide background information about the target audience and purpose of the summary.

6.Constraint Prompt: Add restrictions such as word limits, simple language, and important points to include.

7.Output Format Prompt: Specify the required structure of the final summary using headings and bullet points.

8.Evaluation: Compare the generated outputs to understand how each prompt structure affects the summary.

# Input Article
# Title: The Basics of Blockchain Technology
Input Article – Approximately 500 Words

Blockchain technology is one of the most important innovations in the field of computer science and digital technology. It is a decentralized digital ledger system that records transactions securely, transparently, and permanently. Blockchain has gained significant attention because of its applications in cryptocurrencies, banking, healthcare, supply chain management, education, and many other industries. It provides a reliable method of storing and sharing information without depending entirely on a central authority.

A blockchain is essentially a digital database that stores information in groups called blocks. Each block contains transaction details, a timestamp, and a unique cryptographic code known as a hash. Every block is connected to the previous block through its hash, forming a continuous chain of records. This structure makes it difficult to modify existing information because changing one block would affect all the blocks connected to it. As a result, blockchain provides a high level of data integrity and security.

One of the most important characteristics of blockchain is decentralization. In traditional systems, information is usually controlled and maintained by a central organization, such as a bank or government institution. However, blockchain distributes its database across multiple computers called nodes. Every participating node maintains a copy of the ledger and helps verify transactions. This reduces the risk of a single point of failure and makes the system more reliable.

Another important feature is transparency. In many public blockchain networks, participants can view and verify recorded transactions. Although transaction details are visible, personal identities may remain protected through cryptographic addresses. Blockchain also uses consensus mechanisms to ensure that all participating computers agree on the validity of transactions. Common consensus mechanisms include Proof of Work (PoW) and Proof of Stake (PoS). Proof of Work requires computers to solve complex mathematical problems, while Proof of Stake selects validators based on the cryptocurrency they hold and stake.

Blockchain technology is widely used in different sectors. In finance, it supports cryptocurrencies such as Bitcoin and Ethereum, enabling digital transactions without traditional banking intermediaries. In healthcare, it can help maintain secure medical records and improve information sharing between hospitals. In supply chain management, blockchain allows companies to track products from manufacturers to customers, improving transparency and reducing fraud. Smart contracts are another important application. They are self-executing digital agreements that automatically perform actions when predefined conditions are satisfied.

Despite its advantages, blockchain technology has certain limitations. Some blockchain networks consume significant amounts of electricity, particularly those using Proof of Work. Other challenges include scalability, transaction processing speed, regulatory uncertainty, and implementation costs. Additionally, blockchain transactions are generally difficult to reverse, which can create problems when mistakes occur.

In conclusion, blockchain technology offers a new approach to digital data management by combining decentralization, cryptographic security, transparency, and immutability. Although challenges remain, continuous developments are improving its efficiency and practical applications. Blockchain has the potential to transform industries by making digital transactions more secure, trustworthy, and efficient. Understanding its basic concepts is essential for students and professionals preparing for the future of digital technology.

# 1. Basic Prompt
A Basic Prompt is a simple instruction given to an AI model to perform a specific task without providing additional details or conditions.
# Prompt:
Summarize the given article "The Basics of Blockchain Technology" in a short and understandable manner.
# Output:
Summary: The Basics of Blockchain Technology
Blockchain is a decentralized digital technology used to store and record information securely and transparently. It stores data in blocks that are connected using cryptographic hashes, forming a chain that is difficult to modify.

Unlike traditional systems, blockchain does not depend on a central authority. Instead, multiple computers called nodes maintain and verify the same digital records. Its key features include decentralization, transparency, security, and immutability.

Blockchain is widely used in cryptocurrencies like Bitcoin and Ethereum, healthcare records, banking, supply chain management, and smart contracts. It helps improve data security, reduce fraud, and make transactions more reliable.

However, blockchain has some challenges, including high energy consumption, scalability issues, transaction speed, and implementation costs.

Conclusion: Blockchain is an innovative technology that makes digital transactions and data management more secure, transparent, and trustworthy. It has the potential to transform many industries in the future.

# 2. Role Prompt:
A Role Prompt assigns a specific role or identity to the AI model so that it can generate responses from that particular perspective.
# Prompt:
Act as an experienced technical content writer. Read the article "The Basics of Blockchain Technology" and prepare a clear summary by identifying its main concepts, working process, features, applications, and limitations. 
# Output:
Summary of The Basics of Blockchain Technology
1. Introduction
Blockchain is a decentralized digital ledger technology used to record and store information securely, transparently, and permanently. It eliminates the need for a central authority and is widely used in cryptocurrencies and various industries.
2. Main Concepts
- Blocks: Groups of data containing transaction details and timestamps.
- Hash: A unique cryptographic code that identifies each block.
- Blockchain: A chain of connected blocks that stores transaction records.
- Nodes: Computers that maintain and verify copies of the blockchain.
- Consensus Mechanism: A process through which network participants agree on valid transactions.
- Smart Contracts: Digital agreements that automatically execute when predefined conditions are met.
3. Working Process
Blockchain operates through the following steps:
1. Transaction Initiation: A user initiates a digital transaction.
2. Transaction Verification: Network nodes verify the transaction.
3. Block Creation: Verified transactions are grouped into a block.
4. Consensus: Network participants agree on the validity of the block.
5. Block Addition: The verified block is added to the existing blockchain.
6. Ledger Update: The updated record is distributed across the network.
4. Key Features
- Decentralization: No single authority controls the entire network.
- Transparency: Transactions can be viewed and verified on public blockchains.
- Security: Cryptographic techniques protect transaction records.
- Immutability: Recorded information is difficult to alter.
- Reliability: Distributed records reduce the risk of a single point of failure.
5. Applications
- Banking and Finance: Supports digital currencies and secure transactions.
- Healthcare: Helps maintain secure medical records.
- Supply Chain Management: Tracks products from manufacturers to customers.
- Smart Contracts: Automates agreements and business operations.
- Digital Transactions: Reduces dependence on traditional intermediaries.
6. Limitations
- High electricity consumption in some blockchain networks.
- Scalability issues when handling large transaction volumes.
- Limited transaction processing speed in certain networks.
- High implementation and maintenance costs.
- Regulatory uncertainty and difficulty reversing transactions.
7. Conclusion
Blockchain technology is an innovative approach to digital data management that combines decentralization, cryptographic security, transparency, and immutability. Despite challenges such as energy consumption, scalability, and cost, it has significant potential to transform industries by improving the security, reliability, and efficiency of digital transactions.

# 3. Context Prompt:
A Context Prompt provides background information about the task, target audience, or purpose to help the AI model generate a more relevant and meaningful response.
# Prompt:
I am an undergraduate Information Technology student learning about blockchain technology. I need to understand this topic for my academic studies. Summarize the article "The Basics of Blockchain Technology" using simple English. Explain the important concepts in a way that a beginner can easily understand. 
# Output:
The Basics of Blockchain Technology – Beginner-Friendly Summary
1. What is Blockchain?
Blockchain is a digital technology used to store information and record transactions securely. It works like a digital record book that is shared across many computers instead of being controlled by one person or organization.

For example, when someone sends cryptocurrency to another person, the transaction is recorded in the blockchain.
2. How Does Blockchain Work?
Blockchain works through a series of simple steps:
1. Transaction: A user starts a transaction.
2. Verification: Computers in the network check whether the transaction is valid.
3. Block Creation: Verified transactions are collected into a block.
4. Approval: Network participants agree to approve the block using a consensus mechanism.
5. Adding the Block: The approved block is connected to the previous block.
6. Updating: All participating computers update their records.
This process makes blockchain secure and difficult to change.
3. Important Concepts
- Block: A digital container that stores transaction information.
- Chain: A connection between blocks that forms a continuous record.
- Hash: A unique digital code used to identify and protect a block.
- Nodes: Computers connected to the blockchain network.
- Decentralization: Information is shared across multiple computers instead of being controlled by one central authority.
- Smart Contracts: Digital agreements that automatically perform actions when specific conditions are met.
4. Main Features of Blockchain
1. Security: Uses cryptography to protect information.
2. Transparency: Transactions can be viewed and verified on public blockchains.
3. Decentralization: No single organization controls the entire network.
4. Immutability: Once information is recorded, changing it is extremely difficult.
5. Reliability: Multiple copies of records reduce the risk of data loss.
5. Applications of Blockchain
Blockchain is used in many industries:
- Banking: Secure digital payments and cryptocurrency transactions.
- Healthcare: Secure storage and sharing of medical records.
- Supply Chain: Tracking products from manufacturers to customers.
- Education: Verifying certificates and academic records.
- Business: Automating agreements using smart contracts.
6. Limitations of Blockchain
Although blockchain has many advantages, it also has some disadvantages:
- Some networks consume large amounts of electricity.
- Processing large numbers of transactions can be difficult.
- Transaction speed may be slow in certain networks.
- Implementation can be expensive.
- Government regulations and legal requirements may create challenges.
7. Conclusion
Blockchain is an advanced digital technology that provides a secure, transparent, and decentralized way to store and share information. It is widely used in banking, healthcare, business, and supply chain management. Although it has limitations such as high energy consumption and scalability issues, blockchain has the potential to improve the future of digital technology.
# 4. Constraint Prompt
A Constraint Prompt provides specific rules or limitations that the AI model must follow while generating the response, such as word limits, language, and content requirements.
# Prompt:
Summarize the article "The Basics of Blockchain Technology" by following these conditions:

1. Use simple English.

2. Keep the summary between 80 and 100 words.

3. Include the meaning, working process, important features, and applications of blockchain.

4. Mention at least two limitations.

5. Avoid unnecessary explanations.

6. Do not include information that is not present in the original article.
# Output:
The Basics of Blockchain Technology – Summary
Blockchain is a decentralized digital ledger used to record transactions securely and permanently. It stores information in blocks connected through cryptographic hashes. Transactions are verified by network computers called nodes using consensus mechanisms before being added to the blockchain. Its important features include decentralization, transparency, security, and immutability. Blockchain is used in banking, cryptocurrencies, healthcare, supply chain management, and smart contracts. However, it has limitations such as high electricity consumption, scalability issues, slow transaction speeds, and implementation costs.
# 5. Output Format Prompt
An Output Format Prompt specifies how the AI-generated response should be organized or presented, such as using headings, bullet points, tables, or paragraphs.
# Prompt:
Act as a technical educator preparing study material for undergraduate students. Summarize the article "The Basics of Blockchain Technology" using simple English.

Follow these instructions:

1. Keep the summary between 100 and 120 words.

2. Include only important information from the article.

3. Explain the concepts in a beginner-friendly manner.

4. Do not add external information.

Present the output using the following format:

Title:

Introduction:

Working:

Key Features:

Applications:

Limitations:

Conclusion:
# Output:
Title: The Basics of Blockchain Technology

Introduction:
Blockchain is a decentralized digital ledger that records transactions securely and permanently without a central authority.

Working:
Transactions are verified by computers called nodes, grouped into blocks, and connected using cryptographic hashes. Consensus mechanisms approve new blocks.

Key Features:
Its main features include decentralization, transparency, security, immutability, and reliability.

Applications:
Blockchain is used in banking, cryptocurrencies, healthcare, supply chain management, and smart contracts.

Limitations:
Its limitations include high electricity consumption, scalability issues, slow transaction speeds, and implementation costs.

Conclusion:
Blockchain improves digital security, transparency, and trust, offering potential to transform various industries.

# Comparative Analysis of Prompting Techniques Across AI Platforms for Text Summarization
<img width="766" height="243" alt="image" src="https://github.com/user-attachments/assets/35571ced-1494-4459-b76e-19298a31e328" />
<img width="726" height="245" alt="image" src="https://github.com/user-attachments/assets/0c6e0d30-dd01-4540-81f8-72eca5e7d4db" />

# Overall Evaluation
<img width="518" height="268" alt="image" src="https://github.com/user-attachments/assets/3614ac16-5a06-48b6-8917-8b40b4d774ab" />

# Conclusion:

Based on this qualitative comparison, ChatGPT with role-based prompting is a strong overall choice for text summarization because it can produce clear, accurate, simple, and well-structured summaries. Few-shot prompting is also useful when consistent output is required. Actual performance may vary depending on the article, prompt, and platform version.

## Result
The comparative study shows that ChatGPT with role-based prompting provides a strong overall approach for text summarization. It produces clear, coherent, simple, and well-structured summaries.
- Zero-shot prompting is faster and suitable for simple summarization tasks.
- Few-shot prompting improves consistency and follows the expected output format.
- Chain-of-Thought prompting can help with complex content but may take more time.
- Role-based prompting produces structured and audience-focused summaries.
Among the AI platforms, ChatGPT and Claude are strong choices for generating readable summaries, while Gemini and Copilot also provide useful results.

Final Result: Role-based prompting with ChatGPT is selected as the best overall combination for text summarization based on the qualitative comparison. Actual performance should be verified through practical testing using the same article and evaluation criteria across all platforms.


