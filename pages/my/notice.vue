<template>
	<view class="page">
		<cu-custom bgColor="bg-white" :isBack="true">
			<block slot="backText"></block>
			<block slot="content">平台公告</block>
		</cu-custom>
		<view class="container">
			<view class="article-title">{{title}}</view>
			<view class="article-meta" v-if="publishTime">{{publishTime}}</view>
			<image v-if="cover" class="cover" :src="cover" mode="aspectFill"></image>
			<view class="article-body">
				<rich-text :nodes="content"></rich-text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				id: '',
				content: '',
				title: '',
				publishTime: '',
				cover: ''
			}
		},
		onLoad(e) {
			e.id ? this.id = e.id : '';
			this.getcontent();
		},
		methods: {
			formatRichText(html) {
				if (!html) return '';
				let content = String(html);
				content = content.replace(/<img[^>]*>/gi, (match) => {
					let newMatch = match.replace(/\sstyle=(['"])([\s\S]*?)\1/gi, (styleMatch, quote, styleValue) => {
						if (/max-width\s*:\s*100%/i.test(styleValue)) return styleMatch;
						return ` style=${quote}${styleValue};max-width:100%;height:auto;display:block;${quote}`;
					});
					if (!/\sstyle=/i.test(newMatch)) {
						newMatch = newMatch.replace(/<img/gi, '<img style="max-width:100%;height:auto;display:block;"');
					}
					newMatch = newMatch.replace(/\swidth=(['"])[\s\S]*?\1/gi, '');
					newMatch = newMatch.replace(/\sheight=(['"])[\s\S]*?\1/gi, '');
					return newMatch;
				});
				content = content.replace(/<p(\s[^>]*)?>/gi, (match) => {
					if (/\sstyle=/i.test(match)) return match;
					return '<p style="margin:0 0 16px;line-height:1.8;color:#333;font-size:14px;">';
				});
				content = content.replace(/<a(\s[^>]*)?>/gi, (match) => {
					if (/\sstyle=/i.test(match)) return match;
					return '<a style="color:#00D2D2;word-break:break-all;"';
				});
				return content;
			},
			getPublishTime(item) {
				if (!item) return '';
				return item.time_text || item.create_time || item.createTime || '';
			},
			getcontent() {
				this.util.request('index/new_detail', {
					news: this.id
				}).then(res => {
					const news = res && res.new ? res.new : {};
					this.title = news.title || '';
					this.cover = news.cover || '';
					this.publishTime = this.getPublishTime(news);
					this.content = this.formatRichText(news.content || '');
				})
			}
		}
	}
</script>

<style lang="scss">
.page {
	min-height: 100vh;
	background-color: #fff;
}

.container {
	padding: 24rpx 30rpx 60rpx;
}

.article-title {
	font-size: 36rpx;
	font-weight: 700;
	line-height: 50rpx;
	color: #111;
}

.article-meta {
	margin-top: 12rpx;
	font-size: 24rpx;
	color: #B9B9B9;
	line-height: 32rpx;
}

.cover {
	width: 100%;
	height: 360rpx;
	border-radius: 20rpx;
	margin-top: 24rpx;
}

.article-body {
	margin-top: 20rpx;
	font-size: 28rpx;
	line-height: 48rpx;
	color: #333;
}
</style>
