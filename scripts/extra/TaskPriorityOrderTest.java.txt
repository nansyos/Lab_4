package by.edu.example.taskmanager;

import by.edu.example.taskmanager.model.TaskPriority;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertArrayEquals;

/** Дополнительный корректный тест: приоритеты идут от низкого к высокому. */
class TaskPriorityOrderTest {

    @Test
    void priorityValuesAreOrderedFromLowToHigh() {
        assertArrayEquals(
                new TaskPriority[] {TaskPriority.LOW, TaskPriority.NORMAL, TaskPriority.HIGH},
                TaskPriority.values());
    }
}
