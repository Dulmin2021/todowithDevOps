# Todo App with DevOps

A full-stack todo application built with Next. js, TypeScript, and Prisma, featuring Docker containerization for modern DevOps practices.

## 🚀 Features

- **Next.js 14+** - React framework with App Router
- **TypeScript** - Type-safe development
- **Prisma ORM** - Database management and migrations
- **Docker** - Containerized application with Docker Compose
- **Tailwind CSS** - Utility-first CSS framework
- **ESLint** - Code linting and formatting

## 📋 Prerequisites

Before you begin, ensure you have the following installed: 
- Node.js (v18 or higher)
- npm, yarn, pnpm, or bun
- Docker and Docker Compose (for containerized deployment)

## 🛠️ Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dulmin2021/todowithDevOps.git
   cd todowithDevOps
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   - Copy the `.env` file and configure your database connection
   - Update the necessary environment variables

4. **Run database migrations**
   ```bash
   npx prisma migrate dev
   npx prisma generate
   ```

5. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

### Docker Development

Run the application using Docker Compose for development: 

```bash
docker-compose -f docker-compose.dev.yml up
```

### Docker Production

Build and run the production container:

```bash
docker-compose up --build
```

## 📁 Project Structure

```
todowithDevOps/
├── src/                    # Source code
├── prisma/                 # Prisma schema and migrations
├── public/                 # Static assets
├── Dockerfile              # Docker configuration
├── docker-compose.yml      # Production Docker Compose
├── docker-compose.dev.yml  # Development Docker Compose
├── prisma. config.ts        # Prisma configuration
├── next.config.mjs         # Next.js configuration
├── tailwind.config.ts      # Tailwind CSS configuration
└── tsconfig.json           # TypeScript configuration
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## 🐳 Docker

This project includes Docker support with multi-stage builds for optimized production images. 

### Development
```bash
docker-compose -f docker-compose.dev.yml up
```

### Production
```bash
docker-compose up --build -d
```

## 🗄️ Database

This project uses Prisma as the ORM. Make sure to:
1. Configure your database connection in `.env`
2. Run migrations:  `npx prisma migrate dev`
3. Generate Prisma Client: `npx prisma generate`

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Dulmin2021**
- GitHub: [@Dulmin2021](https://github.com/Dulmin2021)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Dulmin2021/todowithDevOps/issues).

---
