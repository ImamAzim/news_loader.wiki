Welcome to the news_loader wiki!

from html.parser import HTMLParser

class MyHTMLParser(HTMLParser):
    ...:     def handle_starttag(self, tag, attrs):
    ...:         if tag=='img':
    ...:             self.image_link=dict(attrs).get('src')

import feedparser
d = feedparser.parse('https://www.smbc-comics.com/comic/rss')
summary= d.entries[0].summary

parser=MyHTMLParser()
parser.feed(summary)
image_link = parser.image_link



