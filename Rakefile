require "rake/testtask"
require "rubygems/package_task"

Gem::PackageTask.new(Gem::Specification.load("aliyun_intelligent_captcha.gemspec")) do |task|
  task.need_zip = false
  task.need_tar = false
end

Rake::TestTask.new do |task|
  task.libs << "test"
  task.pattern = "test/**/*_test.rb"
end

task default: :test

desc "Build the gem into ./pkg (shortcut for the rubygems package task)"
task build: :gem
