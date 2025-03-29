# **Phase 2: Define**  
## **User Personas, Pain Points, and Journeys**  

---

### **1. User Personas**  

#### **Persona 1: Salon Owner**  
**Name**: Maria Lopez  
**Role**: Owner of "Chic Cuts Salon" (6 stylists, 2 barbers)  
**Demographics**:  
- Age: 42  
- Location: Miami, FL  
- Tech Proficiency: Basic (uses Instagram for promotions, struggles with complex software).  

**Goals**:  
- Reduce no-shows for high-demand services like color treatments.  
- Assign stylists based on expertise (e.g., "Senior stylist for balayage only").  
- Sync online bookings with walk-ins.  

**Frustrations**:  
- "Clients book ‘balayage’ with junior stylists who aren’t trained, leading to complaints."  
- "My barbers hate double bookings—they can’t handle two clients at once like stylists."  
- "Booksy takes 25% commission on every booking. It’s unsustainable."  

---

#### **Persona 2: Barber**  
**Name**: Jamal Carter  
**Role**: Barber at "Fade Master Barbershop"  
**Demographics**:  
- Age: 29  
- Location: Brooklyn, NY  
- Tech Proficiency: Moderate (uses WhatsApp for clients, prefers mobile tools).  

**Goals**:  
- Block time for personal breaks between appointments.  
- See client history (e.g., "Prefers skin fade with line work").  
- Avoid back-to-back appointments (needs 10-minute cleanup buffers).  

**Frustrations**:  
- "Walk-ins mess up my schedule—I need to know who’s coming in advance."  
- "No way to mark a client as a ‘no-show’ so they get charged a deposit next time."  

---

#### **Persona 3: Salon Customer**  
**Name**: Emily Chen  
**Role**: Busy professional booking haircuts/color  
**Demographics**:  
- Age: 31  
- Location: San Francisco, CA  
- Tech Proficiency: High (uses apps for everything).  

**Goals**:  
- Book a senior stylist for color correction.  
- Pay a deposit to secure high-cost appointments.  
- Cancel/reschedule easily without calling.  

**Frustrations**:  
- "I booked a $300 color appointment, but the salon didn’t charge a deposit. The stylist got mad when I canceled last minute."  
- "Why can’t I filter stylists by specialty (e.g., ‘curly hair experts’)?"  

---

### **2. Empathy Maps**  

#### **Salon Owner (Maria)**  
| **Says**                          | **Thinks**                          |  
|------------------------------------|--------------------------------------|  
| “I lose $1k/month to no-shows.”    | “Why can’t I restrict bookings by stylist skill level?” |  
| **Feels**                         | **Does**                            |  
| Overwhelmed by commission fees.    | Manually calls clients to confirm high-value appointments. |  

#### **Barber (Jamal)**  
| **Says**                          | **Thinks**                          |  
|------------------------------------|--------------------------------------|  
| “Walk-ins ruin my flow.”           | “I wish I could set ‘appointment-only’ days.” |  
| **Feels**                         | **Does**                            |  
| Frustrated by no-shows.            | Texts clients directly to remind them. |  

#### **Customer (Emily)**  
| **Says**                          | **Thinks**                          |  
|------------------------------------|--------------------------------------|  
| “I need a specialist for my curly hair.” | “Why is it so hard to find stylists with reviews?” |  
| **Feels**                         | **Does**                            |  
| Anxious about bad haircuts.        | Checks Instagram portfolios before booking. |  

---

### **3. User Journey Maps**  

#### **Journey: Booking a Color Appointment (Emily)**  
| **Stage**         | **Action**                     | **Emotion**       | **Pain Point**               |  
|--------------------|--------------------------------|-------------------|-------------------------------|  
| Research           | Searches "curly hair specialist near me." | Hopeful | Limited filters (can’t sort by expertise). |  
| Booking            | Selects stylist → Sees no deposit option. | Confused | Worries stylist won’t take cancellation seriously. |  
| Post-Booking       | Gets SMS reminder.             | Relieved          | No option to reschedule online. |  

#### **Journey: Managing Walk-Ins (Jamal)**  
| **Stage**         | **Action**                     | **Emotion**       | **Pain Point**               |  
|--------------------|--------------------------------|-------------------|-------------------------------|  
| Morning Setup      | Checks schedule → Sees 3 pre-booked clients. | Prepared | Doesn’t know if walk-ins will disrupt the day. |  
| Mid-Day            | Walk-in arrives during booked slot. | Frustrated | Can’t mark time as "appointment-only." |  
| End of Day         | Misses lunch due to overbooking. | Exhausted | No buffer time between clients. |  

---

### **4. Problem Statement**  
**Hair salons and barbershops** need a **specialized booking platform** that understands industry nuances like service-specific expertise, walk-in management, and deposits for high-cost appointments—because generic tools (e.g., Booksy) prioritize commissions over customization, leading to client dissatisfaction and lost revenue.

---

### **5. MVP Design Insights**  
1. **Service-Specific Staff Assignments**:  
   - Let salon owners restrict bookings to stylists/barbers with the right skills (e.g., "balayage-certified").  
2. **Deposit System**:  
   - Require deposits for services >$100 to reduce no-shows (critical for Emily and Maria).  
3. **Walk-In vs. Appointment Slots**:  
   - Allow barbers like Jamal to mark time slots as "appointment-only" or "walk-ins welcome."  
4. **Buffering Time**:  
   - Auto-add 10-minute buffers between appointments for barbers (prevents burnout).  
