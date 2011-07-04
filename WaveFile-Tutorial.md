**NOTE:** This document covers the non-yet-released 0.4.0 version of the WaveFile gem. Also, I haven't actually run this code yet, so there may be mistakes.

### Reading a Wave File (Auto File Close Edition)

    require 'wavefile'
    
    WaveFile::Reader.new("my_file.wav").each_buffer(4096) do |buffer|
      puts "Read #{buffer.samples.length} samples."
    end


### Reading a Wave File (Manual Edition)

    require 'wavefile'
    
    reader = WaveFile::Reader.new("my_file.wav")
    begin
      while true do
        buffer = reader.read(4096)
        puts "Read #{buffer.samples.length} samples."
      end
    rescue EOFError
      reader.close()
    end


### Reading a Wave File Into a Different Format

    require 'wavefile'
    
    # Assume my_file.wav is stereo and 16-bit
    reader = WaveFile::Reader.new("my_file.wav", Format.new(:mono, 8, 44100)).each_buffer do |buffer|
      puts "Read #{buffer.samples.length} samples."
    end


### Getting Metadata About a Wave File

    require 'wavefile'
    
    info = WaveFile::Reader.info("my_file.wav")
    puts "Channels:         #{info.channels}"
    puts "Bits per sample:  #{info.bits_per_sample}"
    # Etc...


### Writing a Wave File

    require 'wavefile'
    
    format = WaveFile::Format.new(:mono, 16, 44100)
    writer = WaveFile::Writer.new("my_file.wav", format)
    
    # Write a 1 second long 440Hz square wave
    cycle = ([10000] * 50) + ([-10000] * 50)
    220.times do
      buffer = Buffer.new(cycle, format)
      writer.write(buffer)
    end
    
    writer.close()


### Copying a Wave File to Different Format

    require 'wavefile'
    
    WaveFile::Writer.new("copy.wav", WaveFile::Format.new(:stereo, 16, 44100) do |writer|
      WaveFile::Reader.new("original.wav").each_buffer(4096) do |buffer|
        writer.write(buffer)
      end
    end


### Appending Wave Files

    require 'wavefile'
    
    files_to_append = ["file1.wav", "file2.wav", "file3.wav"]

    WaveFile::Writer.new("append.wav", WaveFile::Format.new(:stereo, 16, 44100) do |writer|
      files_to_append.each do |file_name|
        WaveFile::Reader.new(file_name).each_buffer(4096) do |buffer|
          writer.write(buffer)
        end
      end
    end
