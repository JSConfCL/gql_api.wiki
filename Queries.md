# Como crear una query en graphQL

## Contexto
Se necesita crear una query que hace referencia al schema Foo que posee 3 atributos, los cuales son id, isActive y role. Para poder filtrar por usuarios activos e inactivos.

1. Revisar el schema asociado
``` ts
// /src/datasources/db/tables.ts
export const fooSchema = sqliteTable("foo", {
  id: text("id").primaryKey().notNull(),
  isActive: int("isActive", { mode: "boolean" }).default(true), 
  role: text("role", { enum: ["dev", "reviewer"] })
      .default("dev")
      .notNull(),
  ...createdAndUpdatedAtFields,
});
```
2. Verificar que esté instanciado los metodos de `select` e `insert`
``` ts
// /src/datasource/db/CRUD.ts
import { createInsertSchema, createSelectSchema } from "drizzle-zod";
import { fooSchema } from "~/datasources/db/tables";

export const selectFooSchema = createSelectSchema(fooSchema);
export const insertFooSchema = createInsertSchema(fooSchema);
``` 
3. Verificar que este instanciada la referencia al modelo
``` ts
import { z } from "zod";
import { builder } from "~/builder";
import { selectFooSchema } from "~/datasources/db/schema";

type FooGraphqlSchema = z.infer<typeof selectFooSchema>;
export const FooRef = builder.objectRef<FooGraphqlSchema>("Foo");
```