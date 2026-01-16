##  Tech Stack

### Frontend
- **Next.js**
  - Server-Side Rendering (SEO-friendly pages)
  - Client-Side Rendering (contests & dashboards)

---

### Backend
- **Node.js + Express.js**
  - Authentication & authorization
  - Static Information of Socity update from admin pannel
  - User management
  - Contest & ranking services
  - Notifications

- **FastAPI (Python)**
  - Code execution service
  - Contest judge engine
  - High-performance async processing

---

### Database
- **PostgreSQL**
  - Users, contests, problems, submissions
  - Rankings, events, placements, faculty data

- **Redis**
  - Session & cache storage
  - Leaderboard caching
  - Rate limiting
  - Queue backend

---

### Code Execution
- **Docker-based Sandbox**
  - Secure, isolated code execution
  - CPU & memory limits
  - No internet access

---

### Queue & Background Jobs
- **BullMQ + Redis**
  - Submission processing
  - Judge workers
  - Email & notification jobs

---

### Deployment & Infrastructure
- **Azure Virtual Machine**
- **Nginx** (Reverse Proxy)
- **Cloudflare**
  - SSL/TLS
  - WAF & DDoS protection
  - Request routing & filtering
- **Domain Provider**: Namecheap
