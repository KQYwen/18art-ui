<template>
	<view class="page">
		<u-navbar :is-back="false" height="90" :border-bottom="false">
			<view class="slot-wrap">
				<view class="title">发现</view>
				<view class="tabs-wrap">
					<view class="tabs">
						<view :class="act == index?'tabact':'tab_list'" v-for="(item,index) in tabs" :key="index"
							@click="change(index)">{{item}}
							<view class="line" v-if="act == index"></view>
						</view>
					</view>
					<u-icon name="reload" size="38" color="#B9B9B9" @click="getlist"></u-icon>
				</view>
			</view>
		</u-navbar>

		<!-- 二级分类过滤栏 -->
		<view class="filter-bar" v-if="act == 0">
			<view class="search-icon">
				<u-icon name="search" size="40" color="#000"></u-icon>
			</view>
			<scroll-view scroll-x class="filter-scroll">
				<view class="filter-list">
					<view :class="subAct == index ? 'filter-item-act' : 'filter-item'" 
						v-for="(item, index) in subTabs" :key="index"
						@click="subAct = index">
						{{item}}
					</view>
				</view>
			</scroll-view>
		</view>

		<view class="content">
			<!-- 平台公告列表样式优化 -->
			<view class="lists" v-for="(item,index) in list" @click="util.urlTo('/pages/my/notice?id='+item.id)"
				v-if="act == 0 && list!=''">
				<view class="left">
					<view class="title">{{item.title}}</view>
					<view class="bottom-info">
						<view class="tag">运营公告</view>
					</view>
				</view>
				<view class="publish-time">{{getPublishTime(item)}}</view>
				<view class="right">
					<image :src="item.cover" mode="aspectFill"></image>
					<view class="follow-btn">
						<u-icon name="heart-fill" size="24" color="#fff"></u-icon>
						<text>关注</text>
					</view>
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
				tabs: ['平台公告', '新闻发声', '辟谣墙'],
				subTabs: ['全部', '活动公告', '上新公告', '合成公告', '运营公告'],
				act: 0,
				subAct: 0,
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
			getPublishTime(item) {
				return item.time_text || item.create_time || item.createTime || ''
			},
			getlist() {
				if (this.act == 0) {
					this.util.request('index/news').then(res => {
						this.list = res;
						uni.hideLoading()
						uni.stopPullDownRefresh()
					})
				} else {
					this.util.request('index/articles').then(res => {
						this.list = res;
						uni.hideLoading()
						uni.stopPullDownRefresh()
					})
				}
			}
		}
	}
</script>

<style lang="scss">
	.slot-wrap {
		width: 100%;
		display: flex;
		flex-direction: column;
		
		.title {
			text-align: center;
			font-size: 38rpx;
			font-weight: bold;
			color: #000;
			margin-top: 20rpx;
			margin-bottom: 20rpx;
		}
		
		.tabs-wrap {
			display: flex;
			align-items: center;
			justify-content: space-between;
			padding: 0 40rpx;
			
			.tabs {
				display: flex;
				align-items: center;
				
				.tabact {
					position: relative;
					color: #000;
					font-weight: bold;
					font-size: 34rpx;
					margin-right: 40rpx;
					height: 60rpx;
					line-height: 40rpx;

					.line {
						position: absolute;
						bottom: 0;
						left: 50%;
						transform: translateX(-50%);
						width: 40rpx;
						height: 6rpx;
						border-radius: 10rpx;
						background-color: #00D2D2;
					}
				}

				.tab_list {
					color: #999;
					margin-right: 40rpx;
					font-weight: 400;
					font-size: 30rpx;
				}
			}
		}
	}

	.filter-bar {
		display: flex;
		align-items: center;
		padding: 20rpx 30rpx;
		background-color: #fff;
		
		.search-icon {
			margin-right: 20rpx;
			font-weight: bold;
		}
		
		.filter-scroll {
			white-space: nowrap;
			width: 100%;
			
			.filter-list {
				display: flex;
				align-items: center;
				
				.filter-item {
					padding: 10rpx 24rpx;
					background: #F6F6F6;
					border-radius: 30rpx;
					font-size: 26rpx;
					color: #666;
					margin-right: 20rpx;
				}
				
				.filter-item-act {
					padding: 10rpx 24rpx;
					background: #00D2D2;
					border-radius: 30rpx;
					font-size: 26rpx;
					color: #fff;
					margin-right: 20rpx;
				}
			}
		}
	}

	.page {
		min-height: 100vh;
		background-color: #fff;

		.content {
			padding: 20rpx 30rpx;

			.lists {
				display: flex;
				justify-content: space-between;
				padding-bottom: 30rpx;
				margin-bottom: 30rpx;
				border-bottom: 1rpx solid #F6F6F6;

				.left {
					flex: 1;
					display: flex;
					flex-direction: column;
					justify-content: space-between;
					margin-right: 20rpx;
					min-height: 136rpx;

					.title {
						color: #333;
						font-size: 30rpx;
						line-height: 44rpx;
						font-weight: 500;
						display: -webkit-box;
						overflow: hidden;
						-webkit-box-orient: vertical;
						-webkit-line-clamp: 2;
						text-overflow: ellipsis;
					}

					.bottom-info {
						display: flex;
						align-items: center;
						justify-content: flex-start;
						margin-top: 20rpx;
						
						.tag {
							font-size: 22rpx;
							color: #999;
							background-color: #F6F6F6;
							padding: 4rpx 12rpx;
							border-radius: 4rpx;
						}
					}
				}

				.publish-time {
					align-self: flex-end;
					margin-right: 20rpx;
					font-size: 24rpx;
					color: #B9B9B9;
					line-height: 32rpx;
				}

				.right {
					position: relative;
					width: 240rpx;
					height: 136rpx;
					
					image {
						width: 100%;
						height: 100%;
						border-radius: 12rpx;
					}
					
					.follow-btn {
						position: absolute;
						bottom: 10rpx;
						right: 10rpx;
						background-color: rgba(255, 255, 255, 0.6);
						padding: 4rpx 12rpx;
						border-radius: 20rpx;
						display: flex;
						align-items: center;
						
						u-icon {
							margin-right: 4rpx;
						}
						
						text {
							font-size: 20rpx;
							color: #fff;
						}
					}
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
					}
				}
			}
		}
	}
</style>
