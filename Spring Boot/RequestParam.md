# @RequestParam

Used to receive query parameters from URL.

Example URL:

/notes/search?keyword=java

Controller:

@GetMapping("/search")
public String searchNotes(@RequestParam String keyword){
    return keyword;
}

Explanation:

keyword from URL is automatically mapped to the parameter.