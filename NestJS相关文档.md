# NestJS 环境变量配置方法完整对比

## 概述

NestJS 提供了多种环境变量配置方法，每种方法都有其特定的优缺点和适用场景。本文档详细对比了所有可用的配置方法，帮助开发者根据项目需求选择最合适的配置方案。

## 配置方法对比表

| 配置方法                             | 优点                                                                                                                                                                                       | 缺点                                                                                                                  | 适用场景                     | 复杂度   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- | ---------------------------- | -------- |
| **@nestjs/config + .env 文件**       | • 官方推荐，集成度高<br>• 支持自动加载和解析<br>• 提供 ConfigService 统一访问<br>• 支持多环境文件（.env.development, .env.production）<br>• 支持配置验证和类型安全<br>• 支持环境变量优先级 | • 需要额外安装 @nestjs/config<br>• 对于复杂嵌套配置不够直观<br>• 需要手动管理多个环境文件<br>• 字符串类型需要手动转换 | 中小型项目，标准配置需求     | ⭐⭐     |
| **@nestjs/config + 配置工厂**        | • 支持复杂的配置结构<br>• 可以动态生成配置<br>• 支持配置验证和默认值<br>• 类型安全<br>• 支持配置组合和继承<br>• 便于单元测试                                                               | • 配置相对复杂<br>• 需要编写额外的工厂函数<br>• 学习成本较高<br>• 需要维护配置类                                      | 大型项目，复杂配置需求       | ⭐⭐⭐⭐ |
| **@nestjs/config + Joi 验证**        | • 强大的配置验证功能<br>• 支持复杂的验证规则<br>• 提供详细的错误信息<br>• 运行时类型检查<br>• 支持自定义验证器<br>• 支持条件验证                                                           | • 需要学习 Joi 语法<br>• 配置验证规则可能复杂<br>• 增加启动时间<br>• 验证规则维护成本高                               | 对配置安全性要求高的项目     | ⭐⭐⭐   |
| **@nestjs/config + class-validator** | • 基于装饰器的验证<br>• 与 TypeScript 集成良好<br>• 支持嵌套对象验证<br>• 类型安全<br>• 支持自定义验证器<br>• 与 DTO 验证保持一致                                                          | • 需要定义配置类<br>• 验证规则相对复杂<br>• 需要额外依赖<br>• 装饰器语法学习成本                                      | 需要强类型配置的项目         | ⭐⭐⭐   |
| **直接使用 process.env**             | • 无需额外依赖<br>• 简单直接<br>• Node.js 原生支持<br>• 零学习成本<br>• 性能开销最小                                                                                                       | • 缺乏统一管理<br>• 无类型安全<br>• 无验证机制<br>• 代码可读性差<br>• 难以维护                                        | 简单项目或快速原型           | ⭐       |
| **dotenv 库**                        | • 轻量级<br>• 简单易用<br>• 支持 .env 文件加载<br>• 无需框架依赖<br>• 配置灵活                                                                                                             | • 缺乏与 NestJS 集成<br>• 需要手动管理加载时机<br>• 无配置服务<br>• 需要手动处理环境变量                              | 不使用 NestJS 配置模块的项目 | ⭐⭐     |
| **config 包**                        | • 支持多环境配置<br>• 支持多种文件格式（JSON, YAML）<br>• 零配置使用<br>• 支持配置层级和默认值<br>• 支持配置继承<br>• 成熟的生态系统                                                       | • 需要额外安装<br>• 需要特定目录结构<br>• 与 NestJS 集成度不高<br>• 学习成本中等                                      | 传统 Node.js 项目迁移        | ⭐⭐⭐   |
| **YAML 配置文件**                    | • 支持复杂嵌套结构<br>• 可读性高<br>• 支持多环境配置<br>• 支持注释<br>• 人类友好的格式                                                                                                     | • 需要额外依赖（js-yaml）<br>• 需要手动实现加载逻辑<br>• 缺乏类型安全<br>• 解析性能相对较低                           | 配置结构复杂的项目           | ⭐⭐⭐   |
| **JSON 配置文件**                    | • 支持复杂结构<br>• 易于解析<br>• 支持注释（JSONC）<br>• 广泛支持<br>• 性能较好                                                                                                            | • 需要手动实现加载<br>• 缺乏运行时验证<br>• 无类型安全<br>• 不支持多行字符串                                          | 静态配置较多的项目           | ⭐⭐     |
| **环境变量 + 配置映射**              | • 灵活性高<br>• 支持动态配置<br>• 适合容器化部署<br>• 支持运行时配置<br>• 符合 12-Factor App 原则                                                                                          | • 需要手动映射<br>• 缺乏验证<br>• 配置分散<br>• 难以调试<br>• 类型安全需要额外处理                                    | 容器化或云部署项目           | ⭐⭐     |

## 详细配置示例

### 1. @nestjs/config + .env 文件（基础）

```typescript
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ['.env.local', '.env'],
    }),
  ],
})
export class AppModule {}

// 使用
import { ConfigService } from '@nestjs/config';

@Injectable()
export class AppService {
  constructor(private configService: ConfigService) {}

  getPort(): number {
    return this.configService.get<number>('PORT', 3000);
  }
}
```

### 2. @nestjs/config + 配置工厂

```typescript
// config/database.config.ts
export const databaseConfig = () => ({
  database: {
    host: process.env.DB_HOST || 'localhost',
    port: parseInt(process.env.DB_PORT, 10) || 5432,
    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
  },
});

// app.module.ts
ConfigModule.forRoot({
  isGlobal: true,
  load: [databaseConfig],
});
```

### 3. @nestjs/config + Joi 验证

```typescript
import * as Joi from 'joi';

ConfigModule.forRoot({
  isGlobal: true,
  validationSchema: Joi.object({
    NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
    PORT: Joi.number().default(3000),
    DATABASE_URL: Joi.string().required(),
    JWT_SECRET: Joi.string().min(32).required(),
  }),
});
```

### 4. @nestjs/config + class-validator

```typescript
// config/env.validation.ts
import { IsString, IsNumber, IsOptional } from 'class-validator';

export class EnvironmentVariables {
  @IsString()
  NODE_ENV: string;

  @IsNumber()
  @IsOptional()
  PORT: number = 3000;

  @IsString()
  DATABASE_URL: string;
}

// app.module.ts
ConfigModule.forRoot({
  isGlobal: true,
  validate: (config: Record<string, unknown>) => {
    const validatedConfig = plainToClass(EnvironmentVariables, config);
    const errors = validateSync(validatedConfig);

    if (errors.length > 0) {
      throw new Error(errors.toString());
    }
    return validatedConfig;
  },
});
```

### 5. 直接使用 process.env

```typescript
// 简单直接，但缺乏管理
const port = process.env.PORT || 3000;
const dbHost = process.env.DB_HOST || 'localhost';
```

### 6. dotenv 库

```typescript
// main.ts
import * as dotenv from 'dotenv';
dotenv.config();

// 或指定文件
dotenv.config({ path: '.env.production' });
```

### 7. config 包

```typescript
// config/default.json
{
  "server": {
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "port": 5432
  }
}

// config/production.json
{
  "server": {
    "port": 8080
  }
}

// 使用
import * as config from 'config';
const port = config.get<number>('server.port');
```

### 8. YAML 配置文件

```typescript
// config.yaml
server:
  port: 3000
database:
  host: localhost
  port: 5432
  username: ${DB_USERNAME}
  password: ${DB_PASSWORD}

// 加载
import * as yaml from 'js-yaml';
import * as fs from 'fs';

const config = yaml.load(fs.readFileSync('config.yaml', 'utf8'));
```

## 推荐配置方案

### 🥇 基础项目推荐

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: ['.env.local', '.env'],
});
```

### 🥈 生产项目推荐

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: ['.env.local', '.env'],
  validationSchema: Joi.object({
    NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
    PORT: Joi.number().default(3000),
    DATABASE_URL: Joi.string().required(),
  }),
});
```

### 🥉 企业级项目推荐

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  load: [databaseConfig, redisConfig, jwtConfig],
  validationSchema: Joi.object({
    NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
    PORT: Joi.number().default(3000),
    DATABASE_URL: Joi.string().required(),
    REDIS_URL: Joi.string().required(),
    JWT_SECRET: Joi.string().min(32).required(),
  }),
});
```

## 最佳实践

### 1. 环境文件管理

```
.env                    # 默认配置
.env.local             # 本地配置（不提交到版本控制）
.env.development       # 开发环境配置
.env.production        # 生产环境配置
.env.test             # 测试环境配置
```

### 2. 配置验证

- 始终验证必需的环境变量
- 为可选配置提供合理的默认值
- 使用类型安全的配置访问

### 3. 安全考虑

- 敏感信息不要提交到版本控制
- 使用环境变量而不是硬编码
- 定期轮换密钥和密码

### 4. 性能优化

- 避免在配置工厂中进行重计算
- 缓存配置对象
- 使用懒加载非必需配置

## 总结

选择合适的环境变量配置方法需要考虑以下因素：

1. **项目复杂度**：简单项目可以使用基础方法，复杂项目需要更强大的配置管理
2. **团队经验**：选择团队熟悉的方法可以降低学习成本
3. **部署环境**：容器化部署需要考虑环境变量的动态性
4. **安全要求**：生产环境需要配置验证和类型安全
5. **维护成本**：选择易于维护和扩展的配置方案

对于大多数 NestJS 项目，推荐使用 `@nestjs/config` 模块配合适当的验证机制，这样既能满足功能需求，又能保证代码的可维护性和安全性。

