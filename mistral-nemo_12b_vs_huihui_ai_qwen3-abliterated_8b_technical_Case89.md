In the decentralized identity landscape, balancing user privacy, data security, and interoperability requires a multi-layered architectural approach leveraging zero-knowledge proofs (ZKPs), decentralized identifiers (DIDs), and verifiable credentials (VCs). Here's a forensic analysis of these technologies and a comprehensive strategy:

1. **Zero-Knowledge Proofs (ZKPs)**:
   - *Privacy*: ZKPs enable users to prove statements about their data without revealing the data itself. This is crucial for privacy-preserving identity management.
   - *Scalability*: ZKPs can be computationally expensive, which may impact scalability. Layer-2 solutions like zk-Rollups or optimistic rollups can help mitigate this.
   - *Governance*: ZKPs don't directly impact governance. However, they enable privacy-focused governance mechanisms, like private voting.
   - *User Autonomy*: ZKPs empower users by allowing them to control what data they reveal and to whom.

2. **Decentralized Identifiers (DIDs)**:
   - *Interoperability*: DIDs provide a globally unique, resolvable identifier for users, enabling seamless interaction across platforms.
   - *Scalability*: DIDs are lightweight and easy to manage, contributing to scalability. However, decentralized identifier registries could become bottlenecks.
   - *Governance*: DIDs decouple identity from any central authority, promoting decentralized governance. However, managing and updating DIDs requires careful design to prevent loss or misuse.
   - *User Autonomy*: DIDs give users control over their identifiers, enhancing autonomy.

3. **Verifiable Credentials (VCs)**:
   - *Privacy & Security*: VCs allow users to share only the necessary data, reducing exposure. They're tamper-evident and cryptographically secure.
   - *Interoperability*: VCs use standardized formats (e.g., W3C Verifiable Credentials Data Model), promoting interoperability.
   - *Scalability*: VCs can be heavy due to cryptographic signatures. Off-chain storage and zero-knowledge proofs can help manage this.
   - *Governance*: VCs enable decentralized governance by allowing users to manage their credentials and decide when/with whom to share them.
   - *User Autonomy*: VCs empower users by giving them control over their credentials and how they're used.

**Comprehensive Strategy**:

- **Identity Layer**: Implement a decentralized identifier system (e.g., DID:URL, DID:Key) for user identifiers. Use blockchain for decentralized identifier registries to ensure uniqueness and resolvability.

- **Credential Layer**: Implement a verifiable credential system (e.g., based on the W3C Verifiable Credentials Data Model) for managing user data and claims. Use zero-knowledge proofs for privacy-preserving credential verification.

- **Interoperability Layer**: Standardize data formats and communication protocols (e.g., using Decentralized Identifiers and Verifiable Credentials specifications) to ensure seamless interaction across platforms.

- **Scalability Layer**: Implement layer-2 solutions (e.g., zk-Rollups, optimistic rollups) for managing heavy computations and data storage. Consider off-chain storage for VCs.

- **Governance Layer**: Implement decentralized governance mechanisms, such as decentralized autonomous organizations (DAOs) or decentralized identifier governance models, to manage identity systems collectively.

- **User Interface Layer**: Develop user-friendly interfaces and tools to empower users, enabling them to manage their identities, credentials, and privacy settings effectively.

- **Regulatory & Socio-Political Dimensions**: Engage with policymakers, industry stakeholders, and the public to address legal, regulatory, and socio-political challenges related to digital identity management. Promote interoperability and standardization efforts to create a cohesive and accessible ecosystem.

By harmoniously integrating these technologies and following this strategy, we can maximize security and privacy while fostering a cohesive and accessible decentralized identity ecosystem. However, continuous evaluation and adaptation will be necessary to address evolving technical, socio-political, and regulatory challenges.