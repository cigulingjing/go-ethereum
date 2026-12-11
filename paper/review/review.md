## notification for paper 2211

We hope you will consider and revise your paper by following the comments. The final manuscript submission guidelines will be sent shortly. Please keep in mind that your page limit is 20 pages (and up to 24 pages with well-organized appendices). 

Authors of all accepted papers are requested to cover, at least, one regular author registration for their papers to be included in the proceedings. The registration link will be ready soon.

On behalf of the Program Committee, we would like to thank you again for your submission and support, and we hope to see you at the conference. 

Sincerely, 
EISA'26 Chairs

SUBMISSION: 2211
TITLE: EvoCrypt: A Runtime-Upgradable Cryptographic Coprocessor for the Ethereum Virtual Machine

----------------------- REVIEW 1 ---------------------
    
SUBMISSION: 2211
TITLE: EvoCrypt: A Runtime-Upgradable Cryptographic Coprocessor for the Ethereum Virtual Machine

----------- Overall evaluation -----------
SCORE: 2 (accept)
----- TEXT:
The proposed framework decouples a stable contract-facing interface from replaceable WebAssembly (WASM) modules executed in a node-local coprocessor, publishes version metadata and gas parameters on-chain via a Management Contract, and deterministically activates a module at a designated Activation Block so that all nodes with the same chain view select the same version. 

Some issues:
Trust in governance needs more analyses. The upgrade interface admits only a designated governance account, and the paper acknowledges that "authorization alone does not establish implementation correctness."

The WASM runtime's determinism is assumed, not demonstrated. The paper does not specify which WASM runtime is used, how floating-point nondeterminism, memory-growth limits, or host-interface behaviour across client versions are handled, or whether the runtime's validation predicate is itself version-stable across Geth releases.

The gas schedule is not evaluated for its economic properties. The paper does not analyse whether it prices resource use accurately.


----------------------- REVIEW 2 ---------------------

SUBMISSION: 2211
TITLE: EvoCrypt: A Runtime-Upgradable Cryptographic Coprocessor for the Ethereum Virtual Machine

----------- Overall evaluation -----------
SCORE: 1 (weak accept)
----- TEXT:
EvoCrypt addresses a real tension in Ethereum: Solidity implementations of cryptography are gas-expensive, while precompiled contracts are cheap but fixed to the client and require coordinated (potentially hard-forking) upgrades. The design separates a stable contract-facing interface (a unified Management Contract entry point) from replaceable WebAssembly modules executed in a node-local coprocessor. 

The threat model assumes a trusted governance account that "reviews module behavior" but explicitly disclaims establishing implementation correctness.

## 问题整理
审稿人1：
1. 治理内容在文章中缺少具体分析，治理者在整个流程中到底需要负责什么
2. WASM执行时没有在实验中说明，如何处理浮点数运算、内存爆炸问题。
2. 缺少Gas定价机制的经济角度分析，gas定价是否合理。

审稿人2：
1. 该威胁模型假定存在一个受信任的治理账户，负责“审查模块行为”，但明确声明不对其实现的正确性做出保证。

## 提交文件
最后输出文件需要扫描 中文注释问题。

3. Final files should include the following files into one single zip file [EISA26_paper_xxx.zip] (where xxx is the paper ID in EasyChair system):
i.   Latex source or word source files (re-name the main latex file as main.tex)
ii.  A pdf file shows the camera-ready version of your paper
iii. Springer copyright form with your signature in pdf version

## 修改日志
1. 删除治理方不承担错误审批模块后的后果，这类防御性表述。
2. WASM不一致问题，在实验部分补充wasm条件限制，浮点数、内存细节问题的处理。
3. gas经济性问题，在5.4实验部分说明当前基准定价是针对PBKDF算法级别的定价，future work中写明未来需要细粒度实现对应内容。
4. 安全性分析中治理模型假设治理者可信的问题，在第4章节安全性分析威胁模型中进行了详细分析，约束了对应条件。

回应审稿人：
We revised the camera-ready manuscript to address three points raised by the editorial committee. In the evaluation section, we clarified the WASM execution conditions used in our experiments, including how floating-point operations and memory behavior are handled to preserve deterministic execution. In Section 5.4, we clarified that the baseline gas schedule prices PBKDF2 at the algorithm level, and we identified finer-grained pricing that accounts for workload-dependent resource costs as future work. Finally, in the threat model in Section 4, we made the trusted-governance assumption explicit and specified the conditions under which the security guarantees hold.