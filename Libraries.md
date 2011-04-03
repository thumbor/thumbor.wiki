Even though the process of generating safe image URLs is explained in the [[Security]] page, we'll try to provide libraries in each programming language to ease this process.

## Available Libraries

### Python
* [libthumbor](https://github.com/heynemann/libthumbor) - Python library to enable easy usage of thumbor.

### Node.js
* [node-thumbor](https://github.com/fabiomcosta/node-thumbor) - Node.js module to easily generate thumbor encrypted urls.

### Ruby
* [ruby-thumbor](https://rubygems.org/gems/ruby-thumbor) - Ruby's gem to interact with thumbor server.

## Implementing a library

If you want to provide a library to enable easy usage of thumbor in your favorite programming language, please send an e-mail to **timehome@corp.globo.com** and we'll add it here.

Below are all the scenarios we think are worth testing automatically so you can guarantee compatibility with thumbor. Please note that this is not meant to be a replacement for TDD or for any other testing methodology you might want to use. These are just helper scenarios that we thought would help any library developers.

## Library Tests - Decryption of the Encrypted URL

We sincerely advise you to have thumbor installed in your machine, so you can implement a method in your tests that has thumbor decrypt your URL and return a hash with the decrypted options. This way you can make sure your url formatting and encryption are working properly. Here's how it was implemented in Ruby:

    def decrypt_in_thumbor(key, str)
        #bash command to call thumbor's decrypt method
        command = "python -c 'from thumbor.crypto import Crypto; cr = Crypto(\"" << key << "\"); print cr.decrypt(\"" << str << "\")'"

        #execute it in the shell using ruby's popen mechanism
        result = Array.new
        IO.popen(command) { |f| result.push(f.gets) }

        #convert the results from JSON to a Hash so we can assert on it.
        result = result.join('').strip.gsub('"', "@@@").gsub("'", '"').gsub("@@@", '\\"').gsub('True', 'true').gsub('False', 'false') #replacements required to compply with JSON
        JSON.parse(result)
    end

You should be able to implement this easily in any modern programming language. It makes for very reliable tests.

## Library Tests - Scenarios

Remember that these are in pseudo-code (BDD-like) language, and not in any programming language specifically.

### URL Testing

####Scenario 1 - URL method returns the md5 hash if no options specified
    Given
        An image URL of "my.server.com/some/path/to/image.jpg"
    When
        I ask my library for an URL
    Then
        I get "84996242f65a4d864aceb125e1c4c5ba" as URL

####Scenario 2 - URL method raises if no image url specified
    Given
        An image URL of "" or null
    When
        I ask my library for an URL
    Then
        I get an exception that says image URL is mandatory

####Scenario 3 - URL method returns proper width and zero height if only width specified
    Given
        An image URL of "my.server.com/some/path/to/image.jpg"
        And a width of 300
    When
        I ask my library for an URL
    Then
        I get "300x0/84996242f65a4d864aceb125e1c4c5ba" as URL

####Scenario 4 - URL method returns proper height and zero width if only height specified
    Given
        An image URL of "my.server.com/some/path/to/image.jpg"
        And a height of 300
    When
        I ask my library for an URL
    Then
        I get "0x300/84996242f65a4d864aceb125e1c4c5ba" as URL

####Scenario 4 - URL method returns proper height and width
    Given
        An image URL of "my.server.com/some/path/to/image.jpg"
        And a width of 200
        And a height of 300
    When
        I ask my library for an URL
    Then
        I get "200x300/84996242f65a4d864aceb125e1c4c5ba" as URL


    it "should return proper smart url" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :width => 200, :height => 300, :smart => true

        url.should == '200x300/smart/' << image_md5
    end

    it "should return proper flip url if no width and height" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :flip => true

        url.should == '-0x0/' << image_md5
    end

    it "should return proper flop url if no width and height" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :flop => true

        url.should == '0x-0/' << image_md5
    end

    it "should return proper flip-flop url if no width and height" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :flip => true, :flop => true

        url.should == '-0x-0/' << image_md5
    end

    it "should return proper flip url if width" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :width => 300, :flip => true

        url.should == '-300x0/' << image_md5
    end

    it "should return proper flip url if width" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :height => 300, :flop => true

        url.should == '0x-300/' << image_md5
    end

    it "should return horizontal align" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :halign => 'left'

        url.should == 'left/' << image_md5
    end

    it "should not return horizontal align if it is center" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :halign => 'center'

        url.should == image_md5
    end

    it "should return vertical align" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :valign => 'top'

        url.should == 'top/' << image_md5
    end

    it "should not return vertical align if it is middle" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :valign => 'middle'

        url.should == image_md5
    end

    it "should return halign and valign properly" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :halign => 'left', :valign => 'top'

        url.should == 'left/top/' << image_md5
    end

    it "should return meta properly" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :meta => true

        url.should == 'meta/' << image_md5
    end

    it "should return proper crop url" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :crop => [10, 20, 30, 40]

        url.should == '10x20:30x40/' << image_md5
    end

    it "should ignore crop if all zeros" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :crop => [0, 0, 0, 0]

        url.should == image_md5
    end

    it "should have smart after halign and valign" do
        crypto = Thumbor::CryptoURL.new key

        url = crypto.url_for :image => image_url, :halign => 'left', :valign => 'top', :smart => true

        url.should == 'left/top/smart/' << image_md5
    end
