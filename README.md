# student_enrollment-locking-simulation
SQL scripts demonstrating how to prevent duplicate student enrollments using unique constraints and transactions. Includes examples of row-level locking with SELECT FOR UPDATE to handle concurrent updates. Shows how locking preserves consistency in multi-user environments.

## 📊 Final Output

After executing all parts, the final state of the table is:

![Final Output](assets/final_output.png)

- **No duplicate enrollments** ✅  
- **Conflicting updates serialized** ✅  
- **Data integrity preserved** ✅  
