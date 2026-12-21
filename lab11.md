Різниця між interface та abstract class і чому обрано інтерфейс: Інтерфейс описує лише контракт (публічні сигнатури методів) і може реалізовуватися класом у кількох примірниках (implements), тоді як абстрактний клас допускає стан, модифікатори доступу та часткову реалізацію, але успадковується лише один раз. Для TaskStorageInterface обрано інтерфейс, щоб зафіксувати єдиний набір операцій сховища без прив’язки до конкретної реалізації.

Переваги слабого зв’язку (Loose Coupling) для переходу на MySQL (PDO): Оскільки index.php працює з контрактом TaskStorageInterface, достатньо реалізувати новий клас (наприклад, PdoTaskRepository implements TaskStorageInterface) і підставити його замість файлового репозиторію без переписування контролера чи шаблону.

Горизонтальне перевикористання через TimestampableTrait: Оскільки PHP не підтримує множинне спадкування класів, трейт дозволяє додати поля createdAt/updatedAt і методи initTimestamps()/touch() у Task та інші сутності без дублювання коду та без порушення ієрархії класів.

Черговість блоків catch: Блоки перевіряються зверху вниз за першим збігом типу. ValidationException та TaskNotFoundException успадковують TaskManagerException, а всі вони — Throwable, тому ширший catch вище заблокував би вужчі обробники.

Призначення секції finally: Код у finally виконується після try/catch незалежно від того, чи стався виняток (крім примусового завершення процесу exit/die чи фатального збою). Там доцільно закривати дескриптори, з’єднання, знімати блокування або писати аудит.


tasks.json
[
    {
        "id": 1,
        "title": "Підготувати звіт №1",
        "isCompleted": true,
        "deadline": "2026-02-22",
        "createdAt": "2026-12-21 00:58:01",
        "updatedAt": "2026-12-21 00:59:17"
    }
]



TaskStorageInterface.php
PHP
<?php

declare(strict_types=1);

require_once __DIR__ . '/Task.php';

interface TaskStorageInterface
{
    public function findAll(): array;

    public function findById(int $id): ?Task;

    public function add(string $title, ?string $deadline = null): Task;

    public function complete(int $id): bool;

    public function delete(int $id): bool;

    public function countCompleted(): int;

    public function countOverdue(): int;
}


TimestampableTrait.php

<?php

declare(strict_types=1);

trait TimestampableTrait
{
    private string $createdAt;
    private ?string $updatedAt = null;

    public function initTimestamps(?string $createdAt = null, ?string $updatedAt = null): void
    {
        $this->createdAt = $createdAt ?? date('Y-m-d H:i:s');
        $this->updatedAt = $updatedAt;
    }

    public function touch(): void
    {
        $this->updatedAt = date('Y-m-d H:i:s');
    }

    public function getCreatedAt(): string
    {
        return $this->createdAt;
    }

    public function getUpdatedAt(): ?string
    {
        return $this->updatedAt;
    }
}



Exceptions.php

<?php

declare(strict_types=1);

class TaskManagerException extends RuntimeException
{
}

class TaskNotFoundException extends TaskManagerException
{
    public function __construct(int $taskId)
    {
        parent::__construct("Завдання з ідентифікатором #{$taskId} не знайдено.", 404);
    }
}

class ValidationException extends TaskManagerException
{
    private array $errors;

    public function __construct(array $errors)
    {
        $this->errors = $errors;
        parent::__construct('Помилка валідації даних форми: ' . implode(', ', $errors), 422);
    }

    public function getErrors(): array
    {
        return $this->errors;
    }
}

Task.php 
<?php

declare(strict_types=1);

require_once __DIR__ . '/TimestampableTrait.php';

class Task
{
    use TimestampableTrait;

    public function __construct(
        public readonly int $id,
        private string $title,
        private bool $isCompleted = false,
        private ?string $deadline = null,
        ?string $createdAt = null,
        ?string $updatedAt = null,
    ) {
        $this->initTimestamps($createdAt, $updatedAt);
    }

    public function complete(): void
    {
        $this->isCompleted = true;
        $this->touch();
    }

    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'isCompleted' => $this->isCompleted,
            'deadline' => $this->deadline,
            'createdAt' => $this->getCreatedAt(),
            'updatedAt' => $this->getUpdatedAt(),
        ];
    }

    public static function fromArray(array $data): self
    {
        return new self(
            id: (int) $data['id'],
            title: (string) $data['title'],
            isCompleted: (bool) ($data['isCompleted'] ?? false),
            deadline: $data['deadline'] ?? null,
            createdAt: $data['createdAt'] ?? null,
            updatedAt: $data['updatedAt'] ?? null,
        );
    }
}

index.php 

<?php

declare(strict_types=1);

require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/Exceptions.php';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action = $_POST['action'] ?? '';

    try {
        if ($action === 'add') {
            $title = $_POST['title'] ?? '';
            $deadline = trim($_POST['deadline'] ?? '') ?: null;
            $repo->add($title, $deadline);
            $_SESSION['feedback'] = 'Завдання успішно додано!';
            header('Location: index.php');
            exit;
        }

        if ($action === 'complete') {
            $repo->complete((int) ($_POST['id'] ?? 0));
            $_SESSION['feedback'] = 'Статус завдання оновлено!';
            header('Location: index.php');
            exit;
        }

        if ($action === 'delete') {
            $repo->delete((int) ($_POST['id'] ?? 0));
            $_SESSION['feedback'] = 'Завдання видалено!';
            header('Location: index.php');
            exit;
        }
    } catch (ValidationException $e) {
        $formErrors = $e->getErrors();
    } catch (TaskNotFoundException $e) {
        $formErrors = [$e->getMessage()];
    } catch (TaskManagerException $e) {
        $formErrors = ['Помилка програми: ' . $e->getMessage()];
    } catch (Throwable $e) {
        $formErrors = ['Критичний збій обробки запиту. Зверніться до техпідтримки.'];
    } finally {
    }
}