# TP17 - Serialization Benchmark (JSON vs XML vs Protobuf)

## 📋 Description

Performance comparison of different serialization formats for microservices communication. Benchmarks JSON, XML, and Protocol Buffers to analyze speed and payload size.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Node.js | Runtime Environment |
| Protobuf.js | Protocol Buffers |
| xml-js | XML Serialization |
| JSON | Native Serialization |

## 📁 Project Structure

```
TP17-Microservices/
├── index.js               # Benchmark script
├── schema.proto           # Protobuf definition
├── package.json
└── README.md
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP17_ArchitectureMS.git
cd TP17_ArchitectureMS
npm install
node index.js
```

## 📊 Results

| Format | Serialization | Deserialization | Size |
|--------|---------------|-----------------|------|
| JSON | Fast | Fast | Medium |
| XML | Slow | Slow | Large |
| Protobuf | Fastest | Fastest | Smallest |

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="639" height="308" alt="image" src="https://github.com/user-attachments/assets/b873163f-5f04-42dd-9148-72ca84cad98f" />
