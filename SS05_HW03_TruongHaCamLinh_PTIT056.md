# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## Quy trình Cải tiến đầu ra - Robustness & Maintainability

## 1. Phân tích lỗ hổng của mã nguồn ban đầu

Đoạn code ban đầu có thể chạy trong trường hợp dữ liệu đẹp, nhưng không an toàn cho hệ thống ngân hàng thực tế.

Các lỗ hổng chính:

* **Thiếu kiểm tra tài khoản null:**
  `accountRepository.findById(...).orElse(null)` có thể trả về `null`. Nếu tài khoản không tồn tại, dòng `from.setBalance(...)` hoặc `to.setBalance(...)` sẽ gây `NullPointerException`.

* **Thiếu validation số tiền chuyển:**
  Hàm không kiểm tra `amount <= 0`. Nếu người dùng truyền số tiền âm, phép tính sẽ bị đảo chiều, làm sai lệch số dư tài khoản.

* **Không kiểm tra số dư:**
  Tài khoản nguồn có thể không đủ tiền nhưng hệ thống vẫn cho phép trừ tiền, dẫn đến số dư âm.

* **Không có `@Transactional`:**
  Nếu `accountRepository.save(from)` thành công nhưng `accountRepository.save(to)` thất bại, dữ liệu sẽ không nhất quán. Trong nghiệp vụ chuyển tiền, hai thao tác trừ tiền và cộng tiền phải cùng thành công hoặc cùng rollback.

* **Không có Custom Exception:**
  Code không phân biệt lỗi tài khoản không tồn tại, số tiền không hợp lệ hay không đủ số dư. Điều này làm API khó trả thông báo lỗi rõ ràng.

* **Không có Logging:**
  Không ghi log khi bắt đầu giao dịch, khi thành công hoặc khi thất bại. Điều này gây khó khăn cho việc audit, debug và truy vết giao dịch.

* **Dùng `double` cho tiền tệ:**
  `double` có thể gây sai số khi tính toán tài chính. Trong thực tế nên cân nhắc dùng `BigDecimal`, tuy nhiên bài này vẫn giữ `double` để tập trung vào Robustness và Maintainability theo yêu cầu.

---

## 2. Prompt cải tiến vòng 1 - Robustness

```text
Bạn là Senior Java Backend Developer chuyên xử lý nghiệp vụ ngân hàng.

Hãy cải tiến đoạn code chuyển tiền dưới đây theo hướng Robustness.

Yêu cầu:
- Không được để xảy ra NullPointerException khi tài khoản không tồn tại.
- Nếu fromAccountId hoặc toAccountId không tìm thấy, hãy ném AccountNotFoundException.
- Nếu amount <= 0, hãy ném InvalidTransferAmountException.
- Nếu tài khoản nguồn không đủ số dư, hãy ném InsufficientBalanceException.
- Giữ nguyên nghiệp vụ chuyển tiền: trừ tiền tài khoản nguồn và cộng tiền tài khoản đích.
- Viết code rõ ràng, dễ hiểu.

Mã nguồn ban đầu:

public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {

        Account from = accountRepository.findById(fromAccountId).orElse(null);

        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);

        accountRepository.save(to);
    }
}
```

---

## 3. Prompt cải tiến vòng 2 - Maintainability / Clean Code

```text
Tiếp tục cải tiến mã nguồn chuyển tiền ở vòng trước theo hướng Maintainability và Clean Code trong Spring Boot.

Yêu cầu:
- Đánh dấu class bằng @Service.
- Dùng constructor injection thay vì field injection.
- Thêm @Transactional để đảm bảo tính ACID, đặc biệt là Atomicity.
- Sử dụng Lombok @RequiredArgsConstructor để giảm boilerplate code.
- Sử dụng Lombok @Slf4j để ghi log chuyên nghiệp.
- Ghi log khi bắt đầu chuyển tiền, khi chuyển tiền thành công và khi chuyển tiền thất bại.
- Giữ nguyên các Custom Exception đã thiết kế ở vòng 1.
- Không nuốt exception; nếu có lỗi nghiệp vụ, phải ném tiếp exception để transaction rollback.
```

---

## 4. Prompt cải tiến vòng 3 - Context-specific Tuning

```text
Tiếp tục tinh chỉnh mã nguồn AccountService theo bối cảnh nghiệp vụ thực tế.

Yêu cầu:
- Phương thức transfer không trả về void nữa mà trả về TransactionResult.
- TransactionResult gồm các trường:
  + success
  + message
  + fromAccountId
  + toAccountId
  + amount
- Nếu chuyển tiền thành công, trả về TransactionResult thành công.
- Nếu có lỗi nghiệp vụ như không đủ số dư, exception vẫn được ném ra để transaction rollback.
- Viết thêm JUnit 5 test case cho trường hợp chuyển tiền thất bại do không đủ số dư.
- Sử dụng Mockito để mock AccountRepository.
- Mã nguồn cuối cùng cần bao gồm:
  + AccountService
  + TransactionResult
  + Custom Exceptions
  + JUnit test case
```

---

## 5. Mã nguồn Java tối ưu do AI sinh ra

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            double amount
    ) {
        log.info(
                "Start transfer: fromAccountId={}, toAccountId={}, amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        try {
            validateAmount(amount);

            Account fromAccount = accountRepository.findById(fromAccountId)
                    .orElseThrow(() -> new AccountNotFoundException(
                            "Source account not found: " + fromAccountId
                    ));

            Account toAccount = accountRepository.findById(toAccountId)
                    .orElseThrow(() -> new AccountNotFoundException(
                            "Destination account not found: " + toAccountId
                    ));

            validateSufficientBalance(fromAccount, amount);

            fromAccount.setBalance(fromAccount.getBalance() - amount);
            toAccount.setBalance(toAccount.getBalance() + amount);

            accountRepository.save(fromAccount);
            accountRepository.save(toAccount);

            log.info(
                    "Transfer success: fromAccountId={}, toAccountId={}, amount={}",
                    fromAccountId,
                    toAccountId,
                    amount
            );

            return new TransactionResult(
                    true,
                    "Transfer completed successfully",
                    fromAccountId,
                    toAccountId,
                    amount
            );

        } catch (RuntimeException exception) {
            log.error(
                    "Transfer failed: fromAccountId={}, toAccountId={}, amount={}, reason={}",
                    fromAccountId,
                    toAccountId,
                    amount,
                    exception.getMessage()
            );

            throw exception;
        }
    }

    private void validateAmount(double amount) {
        if (amount <= 0) {
            throw new InvalidTransferAmountException(
                    "Transfer amount must be greater than zero"
            );
        }
    }

    private void validateSufficientBalance(
            Account fromAccount,
            double amount
    ) {
        if (fromAccount.getBalance() < amount) {
            throw new InsufficientBalanceException(
                    "Insufficient balance"
            );
        }
    }
}
```

```java
public class TransactionResult {

    private final boolean success;
    private final String message;
    private final Long fromAccountId;
    private final Long toAccountId;
    private final double amount;

    public TransactionResult(
            boolean success,
            String message,
            Long fromAccountId,
            Long toAccountId,
            double amount
    ) {
        this.success = success;
        this.message = message;
        this.fromAccountId = fromAccountId;
        this.toAccountId = toAccountId;
        this.amount = amount;
    }

    public boolean isSuccess() {
        return success;
    }

    public String getMessage() {
        return message;
    }

    public Long getFromAccountId() {
        return fromAccountId;
    }

    public Long getToAccountId() {
        return toAccountId;
    }

    public double getAmount() {
        return amount;
    }
}
```

```java
public class AccountNotFoundException extends RuntimeException {

    public AccountNotFoundException(String message) {
        super(message);
    }
}
```

```java
public class InvalidTransferAmountException extends RuntimeException {

    public InvalidTransferAmountException(String message) {
        super(message);
    }
}
```

```java
public class InsufficientBalanceException extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

---

## 6. JUnit 5 test case cho trường hợp không đủ số dư

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transfer_shouldThrowInsufficientBalanceException_whenBalanceIsNotEnough() {
        Long fromAccountId = 1L;
        Long toAccountId = 2L;
        double transferAmount = 1_000_000;

        Account fromAccount = new Account();
        fromAccount.setId(fromAccountId);
        fromAccount.setBalance(500_000);

        Account toAccount = new Account();
        toAccount.setId(toAccountId);
        toAccount.setBalance(100_000);

        when(accountRepository.findById(fromAccountId))
                .thenReturn(Optional.of(fromAccount));

        when(accountRepository.findById(toAccountId))
                .thenReturn(Optional.of(toAccount));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        fromAccountId,
                        toAccountId,
                        transferAmount
                )
        );

        verify(accountRepository, never()).save(fromAccount);
        verify(accountRepository, never()).save(toAccount);
    }
}
```

---

## 7. Kết luận

Quy trình 3 vòng giúp cải tiến code theo từng lớp chất lượng:

* **Vòng 1:** Làm code an toàn hơn bằng validation và custom exception.
* **Vòng 2:** Làm code phù hợp Spring Boot Production bằng `@Transactional`, Lombok và logging.
* **Vòng 3:** Điều chỉnh theo nghiệp vụ thực tế bằng `TransactionResult` và JUnit test.

Nhờ vậy, đoạn code không chỉ “chạy được” mà còn an toàn hơn, dễ bảo trì hơn và phù hợp hơn với môi trường dự án lớn.
