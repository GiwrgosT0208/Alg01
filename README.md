Cooking_Contest (MySQL)

Overview. A relational schema for a TV-style cooking competition: recipes, cooks, ingredients/food groups, kitchenware/requirements, execution steps, episodes, scores, stars, and participations (proper PKs/FKs).

Key features.

Nutrition UDF: CalculateCalories(fats, protein, carbs) to derive total calories.

Business rules via triggers: prevent consecutive judging, validate mandatory roles (representatives/judges), and compute per-episode winner.

Seed data & analytics queries: 80 recipes + nutrition; example SELECTs for scoring/participation analytics.

Basic RBAC: sample users (cooks, admin_user) with scoped privileges.

Files.

DDL-FINAL.sql — schema, UDF, triggers.

DML-FINAL.sql — inserts, updates (incl. calories calc), sample execution steps.

DB-FINAL.sql — combined build + sample queries.

Quick start.

-- 1) Create schema & functions/triggers
SOURCE DDL-FINAL.sql;

-- 2) Load data
SOURCE DML-FINAL.sql;

-- 3) (Optional) Run combined/demo script
SOURCE DB-FINAL.sql;


Example: auto-compute calories after loading macros

UPDATE Nutritional_Value
SET Total_Calories = CalculateCalories(Fats, Protein, Carbs);
