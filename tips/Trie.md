# Khái niệm
Trie (Prefix Tree) là một cấu trúc dữ liệu dạng cây (Tree), được sử dụng để lưu trữ và tìm kiếm chuỗi (String) một cách hiệu quả.

Trie thường được sử dụng trong:
- Tìm kiếm từ khóa (Search).
- Gợi ý từ khi người dùng nhập (Autocomplete).
- Kiểm tra từ có tồn tại hay không.
- Tìm kiếm tiền tố (Prefix Search).
- Từ điển (Dictionary).

# Code demo

## Khởi tạo TrieNode

```php
class TrieNode
{
    // Nơi lưu ký tự
    public array $children = [];
    // nó là từ cuối hay chưa
    public bool $isEndOfWord = false;
}
```

## Xây dựng Trie

```php
class Trie
{
    private TrieNode $root;

    public function __construct()
    {
        $this->root = new TrieNode();
    }

    // Thêm từ vào Trie
    public function insert(string $word): void
    {
        $current = $this->root;
        // Đem chuỗi rã ra làm mảng
        foreach (str_split($word) as $char) {
            // Nếu từ đó chưa có thì tạo mới
            if (!isset($current->children[$char])) {
                $current->children[$char] = new TrieNode();
            }
            // di chuyển con trỏ tới node vừa tạo
            $current = $current->children[$char];
        }

        $current->isEndOfWord = true;
    }

    // Kiểm tra từ có tồn tại
    public function search(string $word): bool
    {
        $current = $this->root;
        foreach (str_split($word) as $char) {
            // Nếu từ khóa đó chưa có thì báo lỗi
            if (!isset($current->children[$char])) {
                return false;
            }
            $current = $current->children[$char];
        }
        return $current->isEndOfWord;
    }

    // Kiểm tra tiền tố có tồn tại
    public function startsWith(string $prefix): bool
    {
        $current = $this->root;
        foreach (str_split($prefix) as $char) {
            if (!isset($current->children[$char])) {
                return false;
            }
            $current = $current->children[$char];
        }
        return true;
    }
}
```