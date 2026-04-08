<template>
	<view class="page">
		<u-navbar :is-back="false"  height="90">
			<view class="slot-wrap">
				<view class="title">发现</view>
				<view class="tabs">
					<view :class="act == index?'tabact':'tab_list'" v-for="(item,index) in tabs" :key="index"
						@click="change(index)">{{item}}
						<view class="line" v-if="act == index"></view>
					</view>

				</view>
			</view>

		</u-navbar>



		<view class="content">
			<view class="lists" v-for="(item,index) in list" @click="util.urlTo('/pages/my/notice?id='+item.id)"
				v-if="act == 0 && list!=''">
				<view class="left">
					<view class="title">{{item.title}}</view>
					<view class="time">{{item.time_text}}</view>
				</view>
				<view class="right">
					<image :src="item.cover" mode="aspectFill"></image>
				</view>
			</view>
			<view class="lists2" v-for="(item,index) in list" @click="util.urlTo('/pages/my/agreement?id='+item.id)"
				v-if="act == 1 && list!='' && item.id > 9">
				<view class="top_img">
					<image :src="item.cover" mode="aspectFill"></image>
				</view>
				<view class="left">
					<view class="title">{{item.title}}</view>
					<view class="time">
						
						<view class="">{{item.create_time}}</view>
					</view>
				</view>
			</view>

		</view>
	</view>
</template>

<script>
	export default {

		data() {
			return {
				tabs: ['平台公告', '新闻发声'],
				act: 0,
				list: []

			}
		},
		onLoad(e) {
			this.getlist()
		},
		onPullDownRefresh() {
			this.getlist()
		},
		methods: {
			change(index) {
				uni.showLoading({
					mask: true
				})
				this.act = index
				this.getlist()
			},
			getlist() {
				if (this.act == 0) {

					this.util.request('index/news').then(res => {
						this.list = res;
						uni.hideLoading()
					})
				} else {
					this.util.request('index/articles').then(res => {
						this.list = res;
						uni.hideLoading()
					})
				}
			}

		}
	}
</script>

<style lang="scss">
	
	.slot-wrap{
		padding-top:30rpx;
		width:100%;
		.title{
			text-align: center;
			font-size:36rpx;
			color: #000;
			margin-bottom:30rpx;
		}
	}
	.page {
		// background: url('@/static/zhucebg.png') no-repeat;
		// background-size: cover;
		min-height: 100vh;
		background-color: #fff;


		.tabs {
			padding: 0 40rpx;
			display: flex;
			align-items: center;
			background-color: #fff;

			.tabact {
				height: 70rpx;
				line-height: 40rpx;
				padding-bottom: 30rpx;
				color: #000;
				font-weight: 700;
				font-size: 36rpx;
				margin-right: 40rpx;

				.line {
					width: 60rpx;
					height: 10rpx;
					border-radius: 10rpx;
					background-color: rgba(0, 0, 0, .6);
					margin-left: 50rpx;
					margin-top: 20rpx;
				}
			}

			.tab_list {
				height: 70rpx;
				color: rgba(0, 0, 0, .6);
				margin-right: 40rpx;
				padding-bottom: 30rpx;
				font-weight: 400;
				font-size: 30rpx;
			}

		}


		.content {
			margin-top: 20rpx;
			padding: 20rpx 30rpx;

			.lists {
				display: flex;
				align-items: center;
				justify-content: space-between;
				margin-bottom: 40rpx;

				image {
					width: 240rpx;
					height: 130rpx;
				}

				.left {
					width: 420rpx;
				}

				.title {
					color: #000000;
					font-size: 30rpx;
					line-height: 38rpx;
					height: 76rpx;
					font-weight: 400;
					display: -webkit-box;
					overflow: hidden;
					-webkit-box-orient: vertical;
					-webkit-line-clamp: 2;
					text-overflow: ellipsis;
					word-break: break-all;
					white-space: normal;
				}

				.time {
					height: 20rpx;
					font-size: 22rpx;
					color: rgba(0, 0, 0, .4);
					line-height: 20rpx;
					font-weight: 400;
					margin-top: 20rpx;
					
				}
			}

			.lists2 {
				margin-bottom: 40rpx;

				image {
					width: 100%;
					height: 210rpx;
					border-radius: 20rpx;
				}

				.left {
					.title {
						display: block;
						padding: 0 10rpx;
						margin: 24rpx 0 20rpx 0;
						max-width: 670rpx;
						height: 36rpx;
						font-size: 30rpx;
						font-weight: 400;
						color: #000000;
						line-height: 36rpx;
						text-align: left;
						overflow: hidden;
						text-overflow: ellipsis;
						white-space: nowrap;
					}

					.time {
						display: flex;
						align-items: center;
						justify-content: space-between;
						font-weight: 400;

						font-size: 22rpx;
						color: rgba(0, 0, 0, 0.4);
						line-height: 20rpx;

						.type {
							display: inline-block;
							box-sizing: border-box;
							height: 34rpx;
							font-size: 22rpx;
							font-weight: 400;
							color: #666666;
							padding: 0 9rpx;
							line-height: 34rpx;
							border-radius: 5rpx;
							background: #EDEDED;
						}
					}

				}
			}
		}
	}
</style>
