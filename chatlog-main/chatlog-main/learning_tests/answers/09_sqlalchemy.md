# 09 — SQLAlchemy — Answer Key

## Section A

1.

```python
from sqlalchemy import Column, Integer, Text, DateTime, func
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class MdFile(Base):
    __tablename__ = "md_files"
    id = Column(Integer, primary_key=True)
    path = Column(Text, unique=True, nullable=False)
    content = Column(Text, nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now())
```

2. **Engine** = the connection pool / DB entry point. **Session** = a unit-of-work
   / transaction boundary; you add/query objects through it and `commit()`.

3. Mapping:
   - `SELECT` → `session.query(MdFile).all()` / `select(MdFile)`
   - `INSERT` → `session.add(MdFile(...)); session.commit()`
   - `ON CONFLICT` → `from sqlalchemy.dialects.postgresql import insert; stmt = insert(MdFile).values(...).on_conflict_do_update(index_elements=["path"], set_={...})`
   - `DELETE` → `session.query(MdFile).filter_by(path=p).delete()`

4. Raw SQL first → you understand what the ORM emits (the JOINs, the index hit,
   the conflict clause). The ORM hides the SQL; knowing SQL lets you read it when
   it's slow or wrong.

## Section B

Side-by-side: `SELECT path FROM md_files WHERE path = $1` ↔
`session.query(MdFile.path).filter_by(path=p).first()`.
Predict: `.filter_by(path=p).first()` emits `SELECT ... FROM md_files WHERE
md_files.path = %(path)s LIMIT 1`.

## Section C — Gate

ORM read + upsert run and match the raw-SQL results; you can map each ORM call to
its SQL.

**Pass:** Gate passed; recognition level — docs/copy allowed.
