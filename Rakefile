# frozen_string_literal: true

# vi: et lbr sw=2 ts=2 tw=79 wrap
# SPDX-FileCopyrightText: 2021-2026 David Rabkin
# SPDX-License-Identifier: 0BSD

require 'rake/clean'
require 'bundler/gem_helper'
require 'rubocop/rake_task'

CLEAN.include '_site'
CLOBBER.include 'pkg'

module Bundler
  # Drops the "v" prefix that Bundler adds to release tags.
  # This project tags releases with the bare version number.
  class GemHelper
    def version_tag
      version.to_s
    end
  end
end

Bundler::GemHelper.install_tasks

task default: %w[test]

desc 'Build the GitHub Pages site'
task :pages do
  mkdir_p '_site'
  cp '.github/pages/favicon.svg', '_site/favicon.svg'
  sh 'asciidoctor',
     '--attribute', 'docinfo=private',
     '--attribute', 'docinfodir=.github/pages',
     '--attribute', 'pages-build',
     '--failure-level', 'WARN',
     '--out-file', '_site/index.html',
     'README.adoc'
end

RuboCop::RakeTask.new

desc 'Run the test suite'
task :test do
  FileList['test/test_*.rb'].each { |file| ruby file }
end
