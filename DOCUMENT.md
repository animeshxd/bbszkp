$$e : P \times Q \rightarrow G_T$$

where $P$, $Q$, and $G_T$ are groups of prime order $p$.

A Bilinear Mapping is a function that takes two elliptic curve points $(P, Q)$ and maps them to a separate mathematical group $(G_T)$.

Its core property is: 
$$e(a \cdot P, b \cdot Q) = e(P, Q)^{a \cdot b}$$

This means multipliers ($a$ and $b$) can be moved between the input points without changing the final output:
$$e(a \cdot P, b \cdot Q) = e(ab \cdot P, Q) = e(P, ab \cdot Q) = e(b \cdot P, a \cdot Q)$$

| Prover | Verifier |
| --- | --- |
| Secret Key: $sk$ | |
| Public Key: $pk = sk \cdot G$ | |
| $m$ = message we want to sign | |
| $S = sk \cdot H(m)$ | |
| Share only $pk$, $m$, $S$ to Verifier | |
| | Verify $e(G, S) == e(pk, H(m))$ |
| | LHS: $e(G,S) = e(G, sk \cdot H(m)) = e(G, H(m))^{sk}$ |
| | RHS: $e(pk, H(m)) = e(sk \cdot G, H(m)) = e(G, H(m))^{sk}$ |
| | LHS = RHS |

## BBS+ Signatures
Let $e: G_1 \times G_2 \rightarrow G_T$ be a bilinear pairing.

**Prover Setup:**
- $SK$ = random integer of prime order
- PK = $W = g_2^{SK}$ in $G_2$

**Generators:** Publicly known base points:
- $g_1$ and $h_0, h_1, h_2, \ldots, h_n$ (for $n+1$ messages) in group $G_1$
- $g_2$ in group $G_2$
- $h$ = random point $\cdot g_1$

**Messages:**
- $m_1$ = message we want to expose
- $m_2$ = message we want to hide

**Signing:**

To sign $m_1$ and $m_2$, the issuer picks two random numbers $e$ and $s$.

The signature is the tuple $(A, e, s)$, where $A$ is calculated as:
$$\text{Base} = g_1 \cdot h_0^s \cdot h_1^{m_1} \cdot h_2^{m_2}$$
$$A = \text{Base}^{1/(e + x)}$$

**Making Unlinkable:**

Pick random number $r$ and blind the signature:
$$A_{\text{blind}} = A \cdot g_1^r$$

Pick random numbers for challenge: $t_e, t_s, t_{m_2}, t_r$

Create commitment $R$:
$$R = e(g_1, g_2)^{t_r} \cdot e(h_0, g_2)^{t_s} \cdot e(h_2, g_2)^{t_{m_2}} \cdot e(A_{\text{blind}}, g_2)^{-t_e}$$
$$c = \text{Hash}(A_{\text{blind}}, W, m_1, R)$$

$$\text{resp}_e = t_e - (c \cdot e)$$
$$\text{resp}_s = t_s - (c \cdot s)$$
$$\text{resp}_{m_2} = t_{m_2} - (c \cdot m_2)$$
$$\text{resp}_r = t_r - (c \cdot r)$$

**Send to Verifier:** $[A_{\text{blind}}, m_1, c, \text{resp}_e, \text{resp}_s, \text{resp}_{m_2}, \text{resp}_r]$

**Verifier:**

$$R_{\text{rebuilt}} = e(A_{\text{blind}}, W)^c \cdot e(A_{\text{blind}}, g_2)^{\text{resp}_e} \cdot e(h_0, g_2)^{\text{resp}_s} \cdot e(h_2, g_2)^{\text{resp}_{m_2}} \cdot e(g_1, g_2)^{\text{resp}_r} \cdot e(h_1^{m_1}, g_2)^c$$

$$c_{\text{check}} = \text{Hash}(A_{\text{blind}}, W, m_1, R_{\text{rebuilt}})$$

If $c_{\text{check}} = c$, the proof is mathematically valid.
$$R_{\text{rebuilt}} = e(A_{\text{blind}}, W)^c \cdot e(A_{\text{blind}}, g_2)^{\text{resp}_e} \cdot e(h_0, g_2)^{\text{resp}_s} \cdot e(h_2, g_2)^{\text{resp}_{m_2}} \cdot e(g_1, g_2)^{\text{resp}_r} \cdot e(h_1^{m_1}, g_2)^c$$

$$= e(A_{\text{blind}}, W)^c \cdot e(A_{\text{blind}}, g_2)^{c \cdot e - t_e} \cdot e(h_0, g_2)^{t_s - c \cdot s} \cdot e(h_2, g_2)^{t_{m_2} - c \cdot m_2} \cdot e(g_1, g_2)^{t_r - c \cdot r} \cdot e(h_1^{m_1}, g_2)^c$$

$$= e(g_1, g_2)^{t_r} \cdot e(h_0, g_2)^{t_s} \cdot e(h_2, g_2)^{t_{m_2}} \cdot e(A_{\text{blind}}, g_2)^{-t_e} \cdot \left[ e(A_{\text{blind}}, W)^c \cdot e(A_{\text{blind}}, g_2)^{c \cdot e} \cdot e(h_1, g_2)^{c \cdot m_1} \cdot e(h_0, g_2)^{-c \cdot s} \cdot e(h_2, g_2)^{-c \cdot m_2} \cdot e(g_1, g_2)^{-c \cdot r} \right]$$

$$R_{\text{rebuilt}} = R \cdot \text{[The "c" Block]}$$

$$\left[ e(A_{\text{blind}}, W)^c \cdot e(A_{\text{blind}}, g_2)^{ce} \cdot e(h_1, g_2)^{cm_1} \cdot e(h_0, g_2)^{-cs} \cdot e(h_2, g_2)^{-cm_2} \cdot e(g_1, g_2)^{-cr} \right]$$

$$= \left[ \frac{e(A_{\text{blind}}, W) \cdot e(A_{\text{blind}}, g_2)^e \cdot e(h_1^{m_1}, g_2)}{e(h_0^s, g_2) \cdot e(h_2^{m_2}, g_2) \cdot e(g_1^r, g_2)} \right]^c$$

$$= \left[ \frac{e(A_{\text{blind}}, W \cdot g_2^e) \cdot e(h_1^{m_1}, g_2)}{e(g_1^r \cdot h_0^s \cdot h_2^{m_2}, g_2)} \right]^c = 1^c = 1$$

Therefore:
$$R_{\text{rebuilt}} = R \cdot 1 = R$$

$$\text{Hash}(A_{\text{blind}}, W, m_1, R_{\text{rebuilt}}) = \text{Hash}(A_{\text{blind}}, W, m_1, R)$$

## Threshold BBS+
**Issuer:**
- Generates signature for the prover
- Hides the prover's public key $PK_{\text{prover}}$ in the message
- Computes: $$\text{Base} = g_1 \cdot h_0^s \cdot PK_{\text{prover}} \cdot h_2^{m_1} \cdot h_3^{m_2}$$
- Sends $(A, e, s)$ to prover

**Prover:**
- Similar to BBS+, compute: $$\text{resp}_{ls} = t_{ls} - (c \cdot ls)$$
- Send to verifier: $[A_{\text{blind}}, m_1, c, \text{resp}_s, \text{resp}_{m_2}, \text{resp}_{ls}]$

## B-RSA Accumulator

**Issuer:**
- Generates standard RSA modulus: $N = p \cdot q$
- Computes accumulator: $A = g^{y_1 \cdot y_2 \cdot y_3} \bmod N$ (all prover IDs)
- Computes witness: $W = g^{y_2 \cdot y_3} \bmod N$ (excludes prover ID $y_1$)

**Prover:**

Blind the witness with random value $r$:
$$W_{\text{blind}} = W \cdot g^r \bmod N$$

**Verification:**

The relationship holds:
$$W_{\text{blind}}^{y_1} = (W \cdot g^r)^{y_1} = W^{y_1} \cdot g^{r \cdot y_1} = A \cdot g^{r \cdot y_1}$$

Where $r_{\text{prime}} = r \cdot y_1$:
$$W_{\text{blind}}^{y_1} \cdot g^{-r_{\text{prime}}} = A$$

Create commitment $R_{\text{acc}}$ with random challenges $t_{y_1}, t_{r_{\text{prime}}}$:
$$R_{\text{acc}} = W_{\text{blind}}^{t_{y_1}} \cdot g^{-t_{r_{\text{prime}}}}$$

$$c = \text{Hash}(\text{Public Keys}, A, W_{\text{blind}}, R_{\text{acc}})$$

$$\text{resp}_{r_{\text{prime}}} = t_{r_{\text{prime}}} - (c \cdot r_{\text{prime}})$$
$$\text{resp}_{y_1} = t_{y_1} - (c \cdot y_1)$$

**Send to Verifier:** $[W_{\text{blind}}, c, \text{resp}_{r_{\text{prime}}}, \text{resp}_{y_1}]$

**Verification:**

$$R_{\text{acc\_rebuilt}} = A^c \cdot W_{\text{blind}}^{\text{resp}_{y_1}} \cdot g^{-\text{resp}_{r_{\text{prime}}}}$$

$$= A^c \cdot W_{\text{blind}}^{t_{y_1} - c \cdot y_1} \cdot g^{-(t_{r_{\text{prime}}} - c \cdot r_{\text{prime}})}$$

$$= A^c \cdot W_{\text{blind}}^{t_{y_1}} \cdot W_{\text{blind}}^{-c \cdot y_1} \cdot g^{-t_{r_{\text{prime}}}} \cdot g^{c \cdot r_{\text{prime}}}$$

$$= \left[ W_{\text{blind}}^{t_{y_1}} \cdot g^{-t_{r_{\text{prime}}}} \right] \cdot \left[ A^c \cdot W_{\text{blind}}^{-c \cdot y_1} \cdot g^{c \cdot r_{\text{prime}}} \right]$$

$$= R_{\text{acc}} \cdot \left[ A^c \cdot \left( W_{\text{blind}}^{-y_1} \cdot g^{r_{\text{prime}}} \right)^c \right]$$

$$= R_{\text{acc}} \cdot \left[ A^c \cdot A^{-c} \right] = R_{\text{acc}} \cdot 1 = R_{\text{acc}}$$

$$\text{Hash}(\text{Public Keys}, W_{\text{blind}}, R_{\text{acc\_rebuilt}}) = c$$

If the hash matches, the prover is not revoked.