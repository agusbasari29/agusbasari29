# 👨‍💻 Agus Basari Profile

![Profile Banner](https://img.shields.io/badge/Backend%20Developer-Golang-blue)
![Technologies](https://img.shields.io/badge/Tech%20Stack-DevOps%20%26%20Cloud-green)

## 🚀 Tentang Saya

Saya seorang **Web Developer** yang bersemangat dalam membangun aplikasi web yang scalable, efisien, dan modern. Dengan pengalaman dalam berbagai teknologi terkini, saya fokus pada pengembangan backend yang robust dan frontend yang user-friendly.

### 🎯 Spesialisasi

- **Backend Development** dengan Golang dan Node.js
- **Frontend Development** dengan JavaScript dan Next.js
- **Arsitektur Microservices** yang scalable
- **DevOps & Deployment** dengan Docker, Kubernetes, dan Nginx
- **API Design & Development** dengan REST API

## 💻 Teknologi & Keahlian

### 🔧 Backend Technologies
- **Golang** - Pengembangan aplikasi backend yang performant
- **Node.js** - Runtime JavaScript untuk server-side development
- **REST API** - Design dan implementasi API yang robust
- **Microservices Architecture** - Pembangunan sistem yang terdistribusi

### 🎨 Frontend Technologies
- **JavaScript** - Fundamental web development
- **Next.js** - React framework untuk production-grade applications
- **Responsive Design** - UI/UX yang adaptif di berbagai devices

### 🐳 DevOps & Deployment
- **Docker** - Containerization untuk consistency di berbagai environment
- **Nginx** - Web server dan reverse proxy configuration
- **Reverse Proxy** - Load balancing dan security
- **Kubernetes** - Container orchestration untuk scalable deployment

## 📊 Statistik GitHub

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=agusbasari29&show_icons=true&theme=vue-dark)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=agusbasari29&layout=compact&theme=vue-dark)

## 🛠️ Proyek Unggulan

### 1. Microservices E-commerce Platform
- **Tech Stack**: Golang, Docker, Kubernetes, REST API
- **Fitur**: Order processing, user management, payment gateway
- **Arsitektur**: Microservices dengan message queue

### 2. Real-time Analytics Dashboard
- **Tech Stack**: Node.js, Next.js, WebSocket, Docker
- **Fitur**: Real-time data visualization, user authentication
- **Deployment**: Nginx reverse proxy dengan SSL termination

### 3. API Gateway Service
- **Tech Stack**: Golang, REST API, Docker, Nginx
- **Fitur**: Rate limiting, authentication, load balancing
- **Performance**: High throughput dengan low latency

### 4. ONT Device Management System (h1s3-m-go)
- **Tech Stack**: Golang, Gin, Gorm, MariaDB, JWT
- **Fitur**: CRUD devices, monitoring, snapshots
- **API**: RESTful dengan authentication
- **Domain**: ONT/FTTH Network Management

### 5. FTTH Monitoring System
- **Tech Stack**: TypeScript, Next.js
- **Fitur**: Real-time ONT/Fiber network monitoring

### 6. POSPQ FKPQ Kecamatan Cikampek
- **Tech Stack**: Next.js, TypeScript, Prisma, PostgreSQL, Docker, Cloudflare Tunnel
- **Fitur**: Pendaftaran peserta individu & tim, penilaian juri per cabang, live scoreboard real-time, QR check-in, rekap peringkat & medali, multi-event
- **Highlight**: Menghitung headcount anggota tim secara akurat (bukan jumlah tim) di Dashboard dan Live Score
- **Live**: [pospq.fkpqcikampek.my.id](https://pospq.fkpqcikampek.my.id)

## 🎯 Keahlian Khusus

### Backend Development
```go
// Example Golang REST API
func main() {
    router := gin.Default()
    
    api := router.Group("/api/v1")
    {
        api.GET("/users", GetUsers)
        api.POST("/users", CreateUser)
        api.PUT("/users/:id", UpdateUser)
        api.DELETE("/users/:id", DeleteUser)
    }
    
    router.Run(":8080")
}
```

### DevOps Configuration
```yaml
# Docker Compose Example
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
```

## 📈 Kontribusi Open Source

Saya aktif berkontribusi pada berbagai proyek open source, terutama dalam bidang:
- Web framework development
- DevOps tools
- API libraries
- Container orchestration

## 🎓 Sertifikasi & Pelatihan

- [x] Golang Certified
- [x] DevNet Certification
- [x] Alibaba Cloud Certified
- [x] Google Project Management Certified
- [x] Certified Kubernetes Administrator (CKA)
- [x] Docker Certified Associate (DCA)
- [x] AWS Certified Developer

## 📞 Kontak

- **Email**: agusbasari29@gmail.com
- **LinkedIn**: [linkedin.com/in/agus-basari](https://linkedin.com/in/agus-basari)
- **Phone**: +62 856 9439 9449

## 🌟 Fun Facts

- ☕ Code lebih baik dengan secangkir kopi
- 🎮 Gamer di waktu luang
- 📚 Selalu belajar teknologi baru
- 🏃‍♂️ Menyukai olahraga dan aktivitas outdoor

---

![Visitor Count](https://komarev.com/ghpvc/?username=agusbasari29&style=flat-square)
![Profile Views](https://count.getloli.com/get/@:agusbasari29?theme=rule34)

---

*"Code is like humor. When you have to explain it, it's bad."* - Cory House
