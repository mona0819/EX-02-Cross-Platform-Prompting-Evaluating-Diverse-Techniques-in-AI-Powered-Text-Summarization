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
1. Select the technical article "The Basics of Blockchain Technology" (approximately 500 words).
2. Open the four AI platforms: ChatGPT, Gemini, Claude, and Copilot.
3. Enter the same article into each AI platform.
4. Apply the four prompting techniques individually.
5. Generate summaries using each technique.
6. Record the response time and observe the generated summaries.
7. Compare the outputs based on accuracy, coherence, simplicity, speed, and user experience.
8. Identify the best-performing prompting technique and AI platform.

## Prompt Techniques
1. Zero shot prompting:
```
Definition: Giving an instruction to AI without providing examples.

Prompt:
Summarize the following 500-word technical article on "The Basics of Blockchain Technology" in 150 words. Use simple English and include the meaning, working process, advantages, and applications of blockchain.

OUTPUT:
ChatGPT:
Summary: The Basics of Blockchain Technology (150 Words)
Blockchain is a digital technology used to store and share information securely. It is a distributed digital ledger that records transactions in blocks. Each block is connected to the previous block, forming a chain. The information stored in blockchain cannot be easily changed or deleted.
Working Process: When a transaction takes place, it is verified by multiple computers in the network. After verification, the transaction is stored in a block and added to the existing chain. All participants can access the updated information.
Advantages: Blockchain provides high security, transparency, accuracy, and reliability. It reduces fraud, avoids the need for middlemen, and makes transactions faster.
Applications: Blockchain is widely used in banking, cryptocurrency, healthcare, supply chain management, digital identity, and smart contracts.
In conclusion, blockchain is an important technology that helps people share information and perform transactions safely, securely, and transparently.

Gemini:
Please share or paste the article you would like summarized. Once you provide the text, I will write a clear summary in simple English (around 150 words) covering its meaning, working process, advantages, and applications.

Claude:
The Basics of Blockchain Technology
Meaning: Blockchain is a digital record book (ledger) shared across many computers. Data is stored in linked "blocks" that cannot be easily changed.
Working process: When someone makes a transaction, it is sent to a network of computers. These computers check that it is valid. Once approved, the transaction is added to a block. Each block holds a unique code called a hash and the hash of the previous block, forming a secure chain. Changing one block would break the whole chain, so tampering is easy to spot.
Advantages: Blockchain is secure, transparent, and decentralized, so no single authority controls it. It reduces fraud, removes middlemen, and makes transactions faster and cheaper.
Applications: It is used in cryptocurrencies like Bitcoin, banking, supply chain tracking, healthcare records, digital identity, voting systems, and smart contracts.
Paste your article whenever you're ready, and I'll match the summary to it exactly.

Copilot:
I can do that, but the article text is missing.
Please paste the 500-word article on "The Basics of Blockchain Technology", and I’ll summarize it into 150 words in simple English, covering:
Meaning of blockchain
How it works
Advantages
Applications of blockchain technology
```

2. Few-shot Prompting
```
Definition: Providing a few examples before asking AI to perform the task.

Prompt:
Summarize technical topics using the following example.
Example 1:
Input: Cloud computing provides computing services over the internet.
Output: Cloud computing allows users to access computing resources through the internet.

Example 2:
Input: Artificial Intelligence enables machines to perform tasks that require human intelligence.
Output: AI allows machines to perform tasks such as learning, reasoning, and decision-making.
Now summarize the article "The Basics of Blockchain Technology" in 150 words using the same style.

OUTPUT:
ChatGPT:
The Basics of Blockchain Technology – 150 Words

Blockchain is a digital technology that stores information securely in a shared digital ledger. It records data in blocks, which are connected to form a chain. 

Each block contains transaction details and is protected using cryptography.

Blockchain works by verifying transactions through multiple computers in a network. Once verified, the transaction is added to a block and connected to the existing chain. The recorded information is difficult to change, making the system secure and reliable.

Blockchain offers several advantages, including transparency, security, accuracy, and reduced fraud. It also removes the need for middlemen and improves transaction speed.

Blockchain is widely used in cryptocurrency, banking, healthcare, supply chain management, digital identity, and smart contracts.

Overall, blockchain is a reliable technology that helps people store, share, and transfer information safely without depending on a central authority.

Gemini:
The Basics of Blockchain Technology

Blockchain allows groups of computers to store data in a shared digital ledger without a central authority.

In the working process, new transactions are grouped into blocks, checked by network participants, and linked in order to the previous block. Once added, records are difficult to alter because changing one block would require updating the chain across the network.

Key advantages include stronger security, data transparency, and less need for middlemen. Because all participants can verify entries, blockchain reduces tampering and speeds up record sharing.

Common applications include digital payments and cryptocurrencies, supply chain tracking, banking settlements, and digital identity or land records. Organizations use blockchain where trust, auditability, and tamper-resistant history matter.

Claude:
I still don't see the article text in your messages, so this summary is based on general blockchain knowledge, written in the style of your examples. If you paste the article, I'll match it exactly.

The Basics of Blockchain Technology

Blockchain is a digital ledger that allows users to record and share data securely across many computers. Instead of one central authority, the data is stored in a network, so everyone can see the same information.

Blockchain works by grouping transactions into blocks. Computers in the network verify each transaction, and once it is approved, the block is added to the chain. Each block contains a unique hash and the previous block's hash, which links the blocks together. Changing one block breaks the chain, so tampering is easy to detect.

Blockchain offers benefits such as security, transparency, and decentralization. It reduces fraud, removes middlemen, and makes transactions faster and cheaper.

Blockchain is used in many fields such as cryptocurrency, banking, supply chain tracking, healthcare records, digital identity, and voting systems. It also supports smart contracts, which allow agreements to run automatically when conditions are met.

Copilot:
Blockchain technology is a digital system that stores information in connected blocks. It allows data to be recorded securely and shared across a network without a central authority. Blockchain works by grouping transactions into blocks, verifying them through network participants, and linking each block to the previous one. This process creates a transparent and tamper-resistant record of data. Blockchain improves security, reduces fraud, and increases trust because records cannot be easily changed. It also enhances transparency by allowing participants to view verified transactions. Blockchain supports faster and more efficient processes by reducing the need for intermediaries. The technology is widely used in cryptocurrencies, digital payments, supply chain management, healthcare, banking, and smart contracts. Organizations use blockchain to improve data security, track assets, and automate transactions. Overall, blockchain provides a reliable way to store, verify, and share information in a secure, transparent, and decentralized manner.
```

3. Chain-of-Thought Prompting
```
Definition: Asking AI to consider the important aspects of a topic systematically before producing the final answer.

Prompt:
Analyze the article "The Basics of Blockchain Technology" systematically.

Identify:
1. The definition of blockchain.
2. How blockchain works.
3. The role of blocks and cryptography.
4. Advantages and limitations.
5. Real-world applications.
Based on these points, produce a clear and accurate 150-word summary in simple English. Provide only the final summary.

OUTPUT:
ChatGPT: 
Blockchain is a digital technology that stores information securely in a shared and distributed digital ledger. It records transactions in blocks, which are connected to form a continuous chain. Each block contains transaction details and a unique code. Cryptography protects the data and prevents unauthorized changes. Blockchain works by verifying transactions through multiple computers in a network. Once verified, the information is added to a new block and shared with all participants. Its main advantages include security, transparency, accuracy, reliability, and reduced fraud. It also eliminates the need for middlemen and improves transaction efficiency. However, blockchain has some limitations, such as high energy consumption, slower processing in some networks, and technical complexity. Blockchain is widely used in cryptocurrency, banking, healthcare, supply chain management, digital identity, and smart contracts. Overall, blockchain is a secure and transparent technology that helps people store, share, and transfer information without depending on a central authority.

Gemini:
Blockchain is a shared digital ledger that lets a computer network record transactions without a central authority. Users submit transactions that network nodes verify using consensus rules. Valid records are grouped into blocks linked in order to earlier blocks. Each block uses cryptography, including hashing and digital signatures, to lock data and prove identity, making past records hard to alter.

Key advantages include stronger security, auditability, and fewer middlemen. However, limitations include lower transaction speed than centralized databases, high energy or computing overhead in some designs, and complex integration.

Real-world applications span cryptocurrencies and cross-border payments, supply chain tracking, banking settlements, healthcare records, and land registries. Organizations adopt blockchain when multiple parties need shared, tamper-resistant data without relying on one operator.

Claude:
Blockchain is a digital ledger that records transactions across many computers instead of one central system. Transactions are grouped into blocks. Before a block is added, the network's computers verify it using agreed rules, called consensus. Once approved, the block joins the chain.

Cryptography keeps the data safe. Each block has a unique hash, like a digital fingerprint, and also stores the previous block's hash. This links the blocks together, so changing one block breaks the chain and is quickly noticed. Digital signatures prove who made each transaction.

Blockchain offers security, transparency, and decentralization. It reduces fraud and removes the need for middlemen. However, it also has limitations, such as high energy use, slower speeds, storage demands, and difficulty in scaling.

Blockchain is used in cryptocurrencies, banking, supply chain tracking, healthcare records, digital identity, voting, and smart contracts. These uses show how blockchain can make records more trustworthy and easier to share.

Copilot:
Blockchain is a decentralized digital ledger that records and stores transactions across a network of computers. It works by grouping transactions into blocks, which are verified by network participants before being added to a chain of previous blocks. Each block contains transaction data and a cryptographic link to the preceding block, making the records secure and difficult to alter. Cryptography plays a key role in protecting data, ensuring integrity, and building trust among users. Blockchain offers several advantages, including transparency, security, accuracy, and reduced reliance on intermediaries. However, it also has limitations such as scalability challenges, energy consumption in some systems, and regulatory concerns. The technology is widely used in cryptocurrencies, digital payments, supply chain tracking, healthcare record management, banking services, and smart contracts. Overall, blockchain provides a secure and transparent way to record, verify, and share information while supporting greater efficiency and trust in digital transactions.
```

4. Role-based Prompting
```
Definition: Assigning a specific role to AI to generate a response from a particular perspective.

Prompt:
Act as an experienced computer science professor who explains technical concepts to undergraduate students.

Summarize the article "The Basics of Blockchain Technology" in 150 words.

Explain blockchain in simple English, including its working process, advantages, and applications. Avoid complicated technical terminology.

OUTPUT:
ChatGPT:
The Basics of Blockchain Technology – 150 Words
Blockchain is a digital technology used to store and share information securely. It works like a shared digital record book where information is stored in groups called blocks. These blocks are connected to form a chain. When a transaction happens, it is checked by multiple computers in the network. After approval, the information is added to a new block and shared with all participants. Once recorded, the information is very difficult to change, making blockchain secure and trustworthy.

Advantages: Blockchain provides better security, transparency, accuracy, and reliability. It reduces fraud, avoids middlemen, and makes transactions more efficient.

Applications: Blockchain is used in cryptocurrency, banking, healthcare, online payments, supply chain management, digital identity, and smart contracts.

In conclusion, blockchain is a useful technology that helps people store and exchange information safely without depending on a single central authority.

Gemini:
Think of blockchain as a shared digital notebook copied across thousands of computers instead of locked inside one bank or company. Whenever someone records a transaction, computers on the network check that it is valid. Once approved, that record goes into a digital container called a block, which links securely to the previous block—forming a chain.

Because every computer holds an identical copy, no single person can secretly erase or alter past entries. Changing one block breaks the link, alerting the entire network immediately.

This design brings clear advantages: strong security, transparency, and trust without needing middlemen.

Today, blockchain powers cryptocurrencies like Bitcoin, speeds up international money transfers, tracks products across supply chains, and protects medical and land records from tampering. In short, it lets strangers cooperate and verify facts safely online.

Claude:
Imagine a notebook that everyone in a class can see and hold a copy of. Whenever someone records a transaction, such as "Ravi paid Meena ₹100," everyone checks it and adds it to their copy. That shared notebook is the idea behind blockchain.

How it works: Transactions are collected into groups called blocks. The computers in the network check that each block is genuine. Once approved, the block is attached to the previous one, forming a chain. Each block carries a unique digital fingerprint, so changing old records would be noticed immediately.

Advantages: Blockchain is secure, open to everyone in the network, and not controlled by a single authority. It reduces fraud and can cut out middlemen like banks, saving time and cost.

Applications: It powers cryptocurrencies like Bitcoin and is used in banking, supply chain tracking, medical records, digital identity, and voting systems.

As before, I haven't seen the article itself, so send the text if you'd like this matched to it exactly.

Copilot:
Blockchain is a digital system used to store and share information securely. Instead of keeping data in one central place, it is shared across many computers in a network. Information is stored in groups called blocks. When a new transaction occurs, the network checks and verifies it. After verification, the new block is connected to previous blocks, creating a continuous chain of records. This makes the information difficult to change or delete.

One of the main advantages of blockchain is security, as records are protected and cannot be easily altered. It also improves transparency because all participants can view verified information. In addition, blockchain reduces the need for middlemen, making processes faster and more efficient.

Blockchain is used in many fields, including digital payments, cryptocurrencies, banking, healthcare, supply chain management, and smart contracts. Overall, blockchain provides a reliable, secure, and transparent way to record and share information in the digital world.
```

**Comparative Evaluation**

The following is an illustrative evaluation table, not actual measured test results. Replace it with your observations after testing all four platforms.

Rating scale: 1 = Poor, 2 = Fair, 3 = Good, 4 = Very Good, 5 = Excellent.

| Prompting Technique | Accuracy | Coherence | Simplicity | Speed |
|---------------------|----------|----------|-----------|-------|
| Zero-shot           | 4        | 4        | 4         | 5     |
| Few-shot            | 4        | 5        | 5         | 4     |
| Chain-of-Thought    | 5        | 5        | 4         | 3     |
| Role-based          | 4        | 5        | 5         | 4     |

**Platform Comparison**

Illustrative scores for comparison (out of 5):


| AI Platform | Accuracy | Coherence | Simplicity | Speed |
|-------------|----------|----------|-----------|-------|
| ChatGPT     | 5        | 5        | 5         | 4     |
| Gemini      | 4        | 4        | 5         | 4     |
| Claude      | 5        | 5        | 5         | 4     |
| Copilot     | 4        | 4        | 4         | 5     |

## Overall Evaluation Criteria

| Criteria | Description |
|----------|-------------|
| Accuracy | Whether the summary contains correct information. |
| Coherence | Whether the sentences are logically connected. |
| Simplicity | Whether undergraduate students can easily understand the summary. |
| Speed | Time taken by the AI platform to generate the summary. |
| User Experience | Ease of use, readability, and user satisfaction. |

**Final Observation**
1. Zero-shot prompting produces quick summaries with minimal instructions.
2. Few-shot prompting helps maintain a consistent writing style.
3. Chain-of-Thought prompting encourages systematic coverage of important concepts.
4. Role-based prompting produces summaries suited to a particular audience.
   
### Result
Thus, different prompting techniques were tested conceptually across four AI platforms for summarizing blockchain technology. Their effectiveness can be compared using accuracy, coherence, simplicity, speed, and user experience. The best combination should be selected based on the actual experimental observations.

