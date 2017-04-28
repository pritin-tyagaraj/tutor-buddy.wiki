# addStudentToBatch
* Creates a new entry in the students table
* Creates an entry in the mapping table to map student to batch
```sql
CREATE DEFINER=`root`@`%` PROCEDURE `addStudentToBatch`(IN batchId INT(11), IN firstName VARCHAR(255), IN lastName VARCHAR(255), IN phone VARCHAR(255), IN email VARCHAR(255), OUT createdStudentId INT(11))
BEGIN
	START TRANSACTION;
		-- Create a new student entry
		INSERT INTO `students` (first_name, last_name, phone, email, verified) VALUES (firstName, lastName, phone, email, 0);
        SET createdStudentId = LAST_INSERT_ID();
        
        -- Create a new mapping entry to map batch and student. 
		INSERT INTO `batch_student_map` (batch_id, student_id) VALUES (batchId, LAST_INSERT_ID());
    COMMIT;
END
```
---
# deleteBatch
* Deletes the specified batch
* All batch->student mappings for this batch are deleted.
* All tutor->batch mappings for this batch are deleted.
* If the batch has students that do not belong to any other batch, the 'students' table entries for these students are also deleted.
```sql
CREATE DEFINER=`root`@`%` PROCEDURE `deleteBatch`(IN batchId INT(11) )
BEGIN
	DECLARE eachBatchStudent INT;
        DECLARE studentIteratorDone INT DEFAULT FALSE;
    
        -- Find all students that belong to the batch being deleted and belong to no other batch. Such students need to be removed from the 'students' table as well as these records are no longer referenced anywhere else.
	DECLARE cursor_studentsNotInOtherBatches CURSOR FOR
		SELECT a.student_id FROM
			(SELECT student_id
			FROM batch_student_map
			GROUP BY student_id
			HAVING (COUNT(DISTINCT batch_id) = 1)) AS a

			INNER JOIN

			(SELECT student_id
			FROM batch_student_map
			WHERE batch_id = batchId) AS b

			WHERE a.student_id = b.student_id;
        DECLARE CONTINUE HANDLER FOR NOT FOUND SET studentIteratorDone = TRUE;


	START TRANSACTION;
        -- Delete all batch->student mappings for this batch
	DELETE FROM batch_student_map WHERE batch_id = batchId;
        
        -- Delete the tutor->batch mappings for this batch
        DELETE FROM tutor_batch_map WHERE batch_id = batchId;

        -- Delete payments
        DELETE FROM payments WHERE batch_id = batchId;
        
        -- Delete scribbles
        DELETE FROM scribbles WHERE batch_id = batchId;

	-- Delete the batch
        DELETE FROM batches WHERE id = batchId;

	-- For each student in this batch, check if the student belongs to any other batch. If no, then delete the student from the 'students' table.
        OPEN cursor_studentsNotInOtherBatches;
        batchStudentsLoop: LOOP
	    FETCH cursor_studentsNotInOtherBatches INTO eachBatchStudent;
            IF studentIteratorDone THEN
	   	LEAVE batchStudentsLoop;
	    END IF;
            
            DELETE FROM students WHERE id = eachBatchStudent;
        END LOOP;
    COMMIT;
END
```