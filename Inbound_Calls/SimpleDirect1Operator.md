

## ☎️ Incoming Call — Direct to Operator

In this section, I tested how **incoming calls** appear in the CDR table when they go **directly to an extension** (without IVR).  
I made three different test calls using the same trunk.

---

### **Test 1 — Instant Answer**
In the first test, the operator answered the call immediately.  
In the CDR, both `duration` and `billsec` were equal, so there was **no waiting time** before the answer.  
This means the system started billing at the same time the call started ringing.

---

### **Test 2 — Late Answer (via IVR before)**
In the second test, the call first went through an IVR, then was transferred to the operator after a few rings.  
Even though there was a clear delay before the answer, **the waiting time was not calculated correctly** in the CDR.  
Both `duration` and `billsec` showed the same value.  
So, in this case, it was **impossible to measure how long the caller waited**.

---

### **Test 3 — Late Answer (direct to extension)**
Finally, I changed the inbound route and sent the trunk **directly to the extension**.  
In this scenario, I answered the phone **after a few seconds**, and now the CDR correctly showed a difference between `duration` and `billsec` —  
which means the **waiting time** was recorded properly.

---

### **Notes from the CDR**

| Field | Meaning | Observation |
|--------|----------|-------------|
| `dcontext` | The dialplan context where the call was handled. | Even though the call came from outside, the value was `ext-local`. That’s because the inbound route passed the call from `from-trunk` into `ext-local`, where the extension is defined. |
| `lastdata` | The dial command and its parameters. | Example: `SIP/259,,HhtrIb(func-apply-sipheaders^s^1)` — Asterisk dialed SIP extension 259 with several options like hold, hangup handlers, and SIP header application. |
| `duration` vs `billsec` | Total call time vs talking time. | When the trunk was routed directly to the extension, Asterisk correctly separated ringing time from talking time. |

---

📍 **Summary:**  
The key discovery here was that **waiting time (ringing duration)** is only calculated correctly when the trunk routes directly to the extension.  
If the call passes through an IVR or another context before the operator, `duration` and `billsec` become identical — losing the waiting data.

---

## ☎️ Incoming Call — Operator Did Not Answer

In this test, I checked what happens in the **CDR table** when the operator does **not answer** the incoming call.  
There were two different scenarios — one where the call came **directly from the trunk** to the extension,  
and another one where it first passed through the **IVR**.

---

### **Test 1 — Direct Trunk to Extension**
The inbound route sent the trunk directly to extension **259**.  
The operator did not answer, and after **40 seconds**, the call was automatically dropped by Asterisk.

| Field | Value |
|--------|-------|
| `disposition` | NO ANSWER |
| `duration` | 40 |
| `billsec` | 0 |

📍 The call ended automatically after Asterisk reached its default ring timeout.

---

### **Test 2 — Through IVR**
In this case, the call first went through the IVR and then was transferred to the same extension (259).  
The operator still didn’t answer — but this time, the call **stayed active** until **the caller hung up**.  
The CDR shows `duration` = `145`, which means Asterisk didn’t end the call automatically.

| Field | Value |
|--------|-------|
| `disposition` | NO ANSWER |
| `duration` | 145 |
| `billsec` | 145 |

---

### **Observation**
There was **no significant difference** in most CDR fields,  
but the **call termination behavior** was different:
- Direct trunk calls are limited by **Asterisk’s internal timeout** (ring time).  
- Calls that go through an **IVR first** seem to **bypass this timeout**,  
  leaving the hangup decision to the caller.

---

📍 **Summary:**  
When a call is routed through an IVR before reaching the operator, Asterisk **does not cut the call automatically** after ringing.  
This shows that **call control (hangup logic)** can change depending on the context path in the dialplan.

---

## ☎️ Incoming Call — Operator Busy

In this test, I wanted to analyze what happens when the **destination extension is busy** at the moment an incoming call arrives.  
I tested three different situations:  
1. Operator busy with another **internal call**  
2. Operator busy with an **external number**  
3. Incoming call from **trunk while operator is busy**

---

### **Test 1 — Busy with Another Internal Extension**

Two internal extensions were in an active conversation when an incoming call reached one of them.  
This time, the call passed through the IVR before reaching the operator.

| Field | Value |
|--------|-------|
| `lastapp` | Busy |
| `lastdata` | 20 |
| `disposition` | ANSWERED |
| `duration` | 26 |
| `billsec` | 26 |

🧠 **Observations:**
- It was the **first time** that `lastapp` was not `Dial` but `Busy` (with a capital “B”).  
  I’ve seen before that some systems (like Issabel) treat this differently — so it can matter for reports or AGI logic.  
- The `lastdata` value was **20**, which likely represents the **busy tone duration** (the time the caller hears the busy signal).  
- Again, `duration` and `billsec` were equal, meaning **waiting time was not recorded**.  
- I also noticed that `calldate` marks the **start time of the call**, not the end.

---

### **Test 2 — Busy with an External Call**

Then I repeated the same test while the operator was already in a call with an **external number**.

| Field | Value |
|--------|-------|
| `lastapp` | Busy |
| `lastdata` | 20 |
| `disposition` | ANSWERED |
| `duration` | 16 |
| `billsec` | 16 |

📍 No real difference compared to the internal call.  
It seems that the **type of the active call** (internal or external) does **not affect** how the CDR logs a busy event.  
The only thing that may change slightly is the duration of the busy tone.

---

### **Test 3 — Busy Call Coming Directly from the Trunk**

Finally, I tested a call **coming directly from the trunk** while the operator was already busy.  
Interestingly, **no record appeared** in the CDR database at all.

🧩 Possible Reason:
The call never fully entered the Asterisk dialplan.  
Since the destination (extension) was already engaged, **Asterisk rejected the call before generating a CDR record**.  
This behavior depends on the **trunk configuration** and **channel driver settings (PJSIP/SIP)** —  
if the call doesn’t reach a dialplan context, there’s simply **no CDR entry to write**.

---

📍 **Summary:**  
- When an extension is busy, Asterisk logs the event with `lastapp = Busy`.  
- `lastdata` may reflect the **duration of the busy tone**, though it’s not clearly documented.  
- Calls that are rejected at the trunk level may **never appear in the CDR**.  
- `calldate` continues to mark the start time of the call, not its completion.

---

# Asterisk CDR Analysis — Busy vs Reject


---

## 🔹 Test 1 — Reject from Trunk (after 8 seconds)

**Log Summary**
| Field | Value |
|-------|--------|
| `lastapp` | `Dial` |
| `disposition` | `BUSY` |
| `duration` | `8` |
| `billsec` | `0` |


### 🧠 Observation
In this scenario, the call was **rejected from the trunk** after 8 seconds.  
Asterisk clearly **distinguishes** between a *Busy* and a *Reject* state:

- For a **Busy** case, `lastapp = Busy`.
- For a **Reject**, `lastapp` remains `Dial`, but `disposition = BUSY`.

This means the signaling layer reported a `486 Busy Here` (or similar SIP response) — indicating the destination actively rejected the call rather than the channel being occupied.

✅ **Conclusion:**  
Asterisk successfully detects the reject state based on the SIP response and logs it as `BUSY` in `disposition` while keeping `lastapp` as `Dial`.

---

## 🔹 Test 2 — Busy from IVR

**CDR Output (Two Logs for One Call)**

| Field | Log 1 | Log 2 |
|--------|--------|--------|
| `lastapp` | `Dial` | `Busy` |
| `disposition` | `BUSY` | `ANSWERED` |
| `duration` | `9` | `3` |
| `uniqueid` | `1762281097.1473` | `1762281097.1473` |
| `linkedid` | `1762281097.1473` | `1762281097.1473` |

### 🧠 Observation
In this case, the call reached an IVR and was **rejected immediately** by the callee.  
Unlike the trunk test, Asterisk generated **two CDR entries** for a single call:

- The first log (`Dial` + `BUSY`) represents the outbound dialing attempt.
- The second log (`Busy` + `ANSWERED`) represents the IVR’s internal Busy application execution.

Because both records share the same `uniqueid` and `linkedid`, it becomes **hard to distinguish a Reject vs Busy scenario** by CDR alone.

✅ **Conclusion:**  
When a Busy signal is triggered from within IVR or nested dialplans, Asterisk writes multiple CDR rows for one logical call. The correct classification must therefore rely on the **combination of `lastapp`, `disposition`, and `billsec`** rather than a single field.

---

## 🔹 Comparison Table

| Property | Busy (Internal) | Reject (Trunk) |
|-----------|----------------|----------------|
| `lastapp` | `Busy` | `Dial` |
| `disposition` | `ANSWERED` | `BUSY` |
| `billsec` | > 0 | 0 |
| `duration` | short | variable |
| `uniqueid / linkedid` | single record | may appear duplicated (IVR) |
| **Detection Logic** | `lastapp = Busy` | `disposition = BUSY` and `billsec = 0` |

---

## 🔹 Final Notes
Asterisk interprets the `Reject` state based on SIP signaling and marks it distinctly in CDR.  
However, in multi-stage call flows (e.g., IVR, Queues), duplicate records with the same `linkedid` are generated, complicating post-call analysis.  
To correctly classify call outcomes, a combined evaluation of **`lastapp`, `disposition`, and `billsec`** is required.

---

