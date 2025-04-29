## The issue
The [issue](https://github.com/forem/forem/issues/21680) was reported as a bug by @moopet which argued that the current implementation of the Forem's Markdown Editor renderer was not incentivizing the authors to change the default alternative text of uploaded images, making most of the uploaded and posted images have as alternative text "Image description" which impacts negatively the accessibility of the platform.

## Requirements
As a user with a visual disability or impairment, I want to be able to interpret the meaning and representation of an uploaded image on Forem's content.
 
## Design of the fix
Following a discussion regarding the relevance of the issue exposed by @moopet, @benhalpern, the co-founder of the platform, suggested two solutions:
1. On content submission, if an image has the default alternative text, the markdown renderer should change the alternative text to empty.
2. Prior content submission, either on creating or editing of content, an ML/AI tool should generate an editable alternative text on a specific image.

Nonetheless, @benhalpern indicated to first implemented the removal of the default alternative image description and in the near future to target the ML/AI tool integration.

Although the issue was reported on the post submission section of the platform, this issue happened on every section that had a Markdown editor, therefore the fix should be made at the markdown renderer level.

![removed_default_alt_text](https://github.com/user-attachments/assets/b1d536d2-ae74-4f6e-9bbe-bd4b01af18cc)

## Source code files
The source file modified on this issue was:
* app/services/markdown_processor/parser.rb

The source file added on this issue was:
* spec/services/markdown_processor/parser_spec.rb

## Fix source code
By using the `gsub` method paired with a _regex_ expression I replaced the instances of [Image Description] with [].
```ruby
def initialize(content, source: nil, user: nil, liquid_tag_options: {})
+     @content = content.gsub(/!\[Image Description\]/i, '![]')
      @source = source
      @user = user
      @liquid_tag_options = liquid_tag_options.merge({ source: @source, user: @user })
```

Then, to respect the contributing guidelines I added a test case to test the new code implementation:
```ruby
+
+ it "removes alt text if it's the default 'Image Description'" do
+     markdown = '![Image Description](https://example.com/image.jpg)'
+     rendered_html = generate_and_parse_markdown(markdown)
+
+     expect(rendered_html).to include('<img')
+     expect(rendered_html).to include('src="https://example.com/image.jpg"')
+     expect(rendered_html).not_to include('alt="Image Description"')
+ end
+
```
## Submit the fix
A pull request was submitted on the Forem's project Github at https://github.com/forem/forem/pull/21733.